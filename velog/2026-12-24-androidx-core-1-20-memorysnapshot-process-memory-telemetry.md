---
title: "androidx.core 1.20 MemorySnapshot: 앱 안에서 가볍게 재는 프로세스 메모리"
tags: [android, androidx-core, memory, performance]
english_post: /blog/androidx-core-1-20-memorysnapshot-process-memory-telemetry/
---

프로덕션에서 크래시와 프레임 시간은 대부분의 앱이 수집하지만, 메모리를 수집하는 앱은 드물다. 플랫폼 API가 비싸거나, 호출 빈도가 제한되거나, 너무 거칠기 때문이다. 2026년 12월 16일 stable로 나온 `androidx.core` 1.20.0에는 바로 이 빈틈을 겨냥한 작은 클래스가 들어 있다. `androidx.core.os.MemorySnapshot`이다. 커널이 내 프로세스에 대해 기록하는 카운터를 그대로 읽어서 바이트 단위의 `Long` 값으로 돌려준다.

이 글에서는 이 클래스가 무엇을 보고하는지, 내부가 어떻게 동작하는지(1.20.0 소스 jar를 직접 읽었다), 어떤 작업의 메모리 비용을 재는 데 어떻게 쓰는지, 그리고 반복문 안에서 호출하기 전에 알아 둬야 할 1.20.0 빌드의 동작 하나를 다룬다. 코드는 AGP 9.5.3으로 빌드했고, API 24와 API 37에서 Robolectric으로 실행했다.

## 배경: 기존 방법들

안드로이드에는 "메모리를 얼마나 쓰고 있나?"를 묻는 방법이 이미 여럿 있지만, 저마다 걸리는 점이 있다.

- `Debug.getMemoryInfo(Debug.MemoryInfo)`는 사용량을 Dalvik, 네이티브 힙, "그 밖의 모든 것"으로 나눠 준다. 레퍼런스 문서에는 그래픽처럼 보호된 일부 할당은 보지 못할 수 있으니 `ActivityManager.getProcessMemoryInfo`를 쓰라고 적혀 있다.
- `ActivityManager.getProcessMemoryInfo(int[])`는 문서상 "only intended for debugging or building a user-facing process management UI"이다. Android Q부터 일반 앱은 자기 UID로 실행 중인 프로세스의 정보만 받을 수 있고, "the sample rate allowed by this API is significantly limited"이다. 너무 자주 부르면 이전 결과를 그대로 다시 받는다.
- `Debug.getPss()`는 smaps에서 PSS를 읽는다. `Debug.getRss()`는 "as given by the status file" RSS를 읽지만, API level 35에서야 추가되었다.

`MemorySnapshot`은 이들 옆에 놓이는 API다. KDoc은 이 클래스를 "a lightweight, point-in-time snapshot of memory metrics"라고 소개하고, 용도로 "routine telemetry, performance monitoring, and regression tracking"을 든다. 그리고 `Debug.getMemoryInfo`, `getProcessMemoryInfo`와 비교하며 "expensive system traversals or platform rate-limiting"을 피한다고 말한다. `core` 1.20.0의 최소 버전인 `minSdk` 24부터 동작한다.

이 클래스는 1.20.0-alpha01(2026년 11월 18일)에 처음 등장했다. 해당 릴리스 노트는 "low-overhead, point-in-time process and UID cgroup memory statistics for processes belonging to the calling application"을 제공한다고 설명한다. 1.20.0 stable 노트의 "Important changes" 목록에는 다시 나오지 않지만, 1.20.0 AAR에 public으로 들어 있고 레퍼런스 페이지에도 "Added in 1.20.0"이라고 되어 있다.

## API

companion object에 팩토리 함수가 두 개 있고, 둘 다 `@JvmStatic`이다.

- `MemorySnapshot.capture()`: 호출한 프로세스. `capture(0)`으로 정의되어 있다.
- `MemorySnapshot.capture(pid: Int)`: 다른 프로세스. "must belong to the calling application"이어야 한다. 예를 들어 `:remote` 서비스 프로세스다.

둘 다 `MemorySnapshot?`을 반환한다. 모든 프로퍼티는 바이트 단위 `Long`이고, 기기가 제공하지 못하는 값은 `-1L`이다.

| 프로퍼티 | 기기에서의 출처 (KDoc과 코드 기준) |
|---|---|
| `rssBytes` | `/proc/<pid>/status`의 `VmRSS` |
| `anonRssBytes` | `RssAnon`: Java 힙, 네이티브 힙, 스레드 스택 |
| `fileRssBytes` | `RssFile`: DEX, `.so` 파일, 에셋 |
| `shmemRssBytes` | `RssShmem`: memfd/ashmem |
| `swapBytes` | `VmSwap`: swap이나 zRAM으로 나간 익명 메모리 |
| `vssBytes` | `VmSize`: 가상 주소 공간 |
| `rssHwmBytes` | `VmHWM`: 프로세스 수명 동안의 최대 RSS |
| `processMemoryUsageBytes` | 프로세스 cgroup의 `memory.current` |
| `packageMemoryUsageBytes` | UID cgroup의 `memory.current` (앱의 모든 프로세스) |

KDoc은 값의 해석에 대해 꽤 직설적이다. `vssBytes`는 "does NOT reflect the physical memory consumed, and is NOT indicative of memory leaks or OOM risks"이다. `rssHwmBytes`는 "does NOT reset between snapshots"이다. 또 메모리 압박이 있으면 익명 페이지가 zRAM으로 옮겨질 수 있으므로, `anonRssBytes`의 KDoc은 익명 메모리 전체를 보려면 `swapBytes`와 합치라고 권한다. KDoc에 따르면 두 cgroup 값은 Android 17 이상이 필요하고, 그 아래에서는 `-1L`이다.

## 동작 방식

구현은 Kotlin 파일 하나, `androidx/core/os/MemorySnapshot.kt`이고 약 500줄이다. 1.20.0에서 `capture(pid)`가 하는 일은 다음과 같다.

1. **pid 검증.** 음수 pid는 `IllegalArgumentException`을 던진다. 0이나 `Process.myPid()`가 아닌 pid에 대해서는 `Os.kill(pid, 0)`을 호출한다. 시그널은 보내지 않고 권한만 확인하는 호출이다. `EPERM`이면 `IllegalArgumentException("Process $pid does not belong to the calling application")`이 된다. 이미 없어진 프로세스처럼 다른 오류가 나면 `capture`는 `null`을 반환한다.
2. **`/proc/self/status`(또는 `/proc/<pid>/status`) 읽기.** 1 KB `BufferedReader`로 읽고, 필요한 일곱 줄을 찾으면 멈춘다. 숫자는 손으로 짠 작은 파서가 그 자리에서 파싱한다. 이 파서는 할당을 하지 않고, 잘못된 입력이나 오버플로에서는 예외 대신 `-1`을 돌려준다.
3. **UID cgroup 찾기.** `/proc/self/fd`를 나열하고 각 항목에 `Os.readlink`를 호출해서, `/sys/fs/cgroup/apps/uid_…`, `/sys/fs/cgroup/system/uid_…`, `/sys/fs/cgroup/uid_…`를 가리키는 디스크립터를 찾는다. 찾으면 그 디스크립터를 통해 프로세스(`pid_<pid>/memory.current`)와 UID 전체의 `memory.current`를 읽는다.
4. **보조 프로세스용 폴백.** 다른 프로세스의 `/proc/<pid>/status`를 읽을 수 없지만 cgroup은 쓸 수 있으면, cgroup의 `memory.stat`에서 `anon`, `file`, `shmem`을 가져온다. cgroup v2에서는 `file`에 shmem 페이지가 포함되므로 `file`에서 `shmem`을 빼고, RSS와 최댓값은 `memory.current`와 `memory.peak`로 추정한다.
5. **`null` 반환.** `rssBytes`가 없거나, 호출한 프로세스 자신인데 `vssBytes`가 없으면 `null`이다.

문서에 작은 차이가 하나 있다. 1.20.0의 `capture()` KDoc은 "both `VmRSS` and `VmSize` are unavailable"일 때 `null`을 반환한다고 하지만, 코드는 둘 중 하나만 없어도 `null`을 반환한다. 현재 `androidx-main` 소스에서는 이 문장이 "either `VmRSS` or `VmSize`"로 고쳐져 있다.

## 코드: 작업 하나의 메모리 재기

사용한 버전: `androidx.core:core-ktx:1.20.0`, 내장 Kotlin 지원을 쓰는 AGP 9.5.3(`buildEnvironment` 기준 Kotlin Gradle plugin 2.2.10), Gradle 9.9.4, compileSdk 37.2, Robolectric 4.18.1, OpenJDK 21. 저장소는 `google()`과 Maven Central이다. 모듈 파일은 다음과 같다.

```kotlin
plugins {
    id("com.android.application")
}

android {
    namespace = "dev.example.memsnap"
    compileSdk {
        version = release(37) { minorApiLevel = 2 }
    }
    defaultConfig {
        minSdk = 24
        targetSdk = 37
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.20.0")

    testImplementation("junit:junit:4.13.2")
    testImplementation("androidx.test.ext:junit:1.3.0")
    testImplementation("org.robolectric:robolectric:4.18.1")
}
```

헬퍼는 라이브러리에 들어 있는 "메모리 변화량" 샘플을 따른다. 작업 전후에 스냅샷을 찍고 익명 RSS와 swap의 합을 비교한다. 그래야 작업 도중 zRAM으로 밀려난 페이지도 계산에 들어간다.

```kotlin
package dev.example.memsnap

import androidx.core.os.MemorySnapshot

/** Anonymous memory including swap, or -1 if either value is unavailable. */
val MemorySnapshot.anonFootprintBytes: Long
    get() = if (anonRssBytes >= 0 && swapBytes >= 0) anonRssBytes + swapBytes else -1L

class MeasuredResult<T>(val value: T, val anonDeltaBytes: Long?, val peakRssBytes: Long?)

/**
 * Runs [block] between two snapshots. The delta is null when a snapshot or a value is missing.
 * Call it off the main thread: capture() does file I/O.
 */
inline fun <T> measureAnonMemory(block: () -> T): MeasuredResult<T> {
    val before = MemorySnapshot.capture()
    val value = block()
    val after = MemorySnapshot.capture()
    if (before == null || after == null) return MeasuredResult(value, null, null)
    val b = before.anonFootprintBytes
    val a = after.anonFootprintBytes
    val delta = if (a >= 0 && b >= 0) a - b else null
    val peak = after.rssHwmBytes.takeIf { it >= 0 }
    return MeasuredResult(value, delta, peak)
}
```

Robolectric에서 이게 왜 동작할까? `MemorySnapshot`은 평범한 파일 I/O와 `android.system.Os` 호출로만 이루어져 있고, 이 테스트는 리눅스 호스트에서 돌았다. 그래서 `capture()`는 테스트 JVM의 실제 `/proc/self/status`를 읽는다. 따라서 아래 숫자는 안드로이드 앱이 아니라 JVM의 숫자지만, 실행되는 코드 경로는 라이브러리 그대로다. 테스트는 다음과 같다.

```kotlin
package dev.example.memsnap

import android.os.Build
import android.os.Process
import androidx.core.os.MemorySnapshot
import androidx.test.ext.junit.runners.AndroidJUnit4
import java.io.File
import java.io.FileInputStream
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.annotation.Config

@RunWith(AndroidJUnit4::class)
@Config(sdk = [24, 37])
class MemorySnapshotTest {
    private fun mb(bytes: Long) = if (bytes < 0) "$bytes" else "${bytes / (1024 * 1024)} MB"

    @Test
    fun currentProcess() {
        println("SDK_INT=${Build.VERSION.SDK_INT}")
        val s = MemorySnapshot.capture() ?: error("capture() returned null")
        println("rss=${mb(s.rssBytes)} anon=${mb(s.anonRssBytes)} file=${mb(s.fileRssBytes)} shmem=${mb(s.shmemRssBytes)}")
        println("swap=${mb(s.swapBytes)} vss=${mb(s.vssBytes)} hwm=${mb(s.rssHwmBytes)}")
        println("anon+file+shmem == rss: ${s.anonRssBytes + s.fileRssBytes + s.shmemRssBytes == s.rssBytes}")
        println("processCgroup=${s.processMemoryUsageBytes} packageCgroup=${s.packageMemoryUsageBytes}")
    }

    @Test
    fun measureAllocation() {
        val result = measureAnonMemory {
            // 64 MiB, one write per 4 KiB page so the pages become resident.
            ByteArray(64 * 1024 * 1024).also { a -> for (i in a.indices step 4096) a[i] = 1 }
        }
        println("allocated=${mb(result.value.size.toLong())} anonDelta=${result.anonDeltaBytes?.let(::mb)} peak=${result.peakRssBytes?.let(::mb)}")
    }

    @Test
    fun otherProcesses() {
        val child = ProcessBuilder("sleep", "30").start()
        Thread.sleep(500) // give the child time to exec `sleep`
        val live = MemorySnapshot.capture(child.pid().toInt())
        println("child alive: rss=${live?.rssBytes?.div(1024)} KB vss=${live?.vssBytes?.div(1024)} KB")
        child.destroy()
        child.waitFor()
        println("child exited: ${MemorySnapshot.capture(child.pid().toInt())}")
        try {
            MemorySnapshot.capture(-1)
        } catch (e: IllegalArgumentException) {
            println("capture(-1): ${e.message}")
        }
    }

    @Test
    fun captureCostVersusOpenFds() {
        fun fdCount() = File("/proc/self/fd").list()!!.size
        fun avgMicros(op: () -> Unit): Long {
            repeat(200) { op() } // warm-up
            val n = 2000
            val start = System.nanoTime()
            repeat(n) { op() }
            return (System.nanoTime() - start) / n / 1000
        }
        val capture = { MemorySnapshot.capture(); Unit }
        val statusOnly = { File("/proc/self/status").readLines(); Unit }
        println("open fds=${fdCount()} capture=${avgMicros(capture)} us status read=${avgMicros(statusOnly)} us")
        val extra = List(2000) { FileInputStream("/dev/null") }
        println("open fds=${fdCount()} capture=${avgMicros(capture)} us status read=${avgMicros(statusOnly)} us")
        extra.forEach { it.close() }
        println("Process.myPid()=${Process.myPid()} host pid=${ProcessHandle.current().pid()}")
    }
}
```

API 37에서 `gradle :app:testDebugUnitTest -i`를 실행한 출력이다. 테스트 이름이 적힌 `#` 줄은 내가 추가했다. API 24 실행도 같은 패턴을 보였고, 실행마다 JVM 상태가 다르기 때문에 절댓값만 달랐다.

```text
# currentProcess
SDK_INT=37
rss=430 MB anon=397 MB file=33 MB shmem=0 MB
swap=0 MB vss=3107 MB hwm=430 MB
anon+file+shmem == rss: true
processCgroup=-1 packageCgroup=-1

# otherProcesses
child alive: rss=1788 KB vss=2752 KB
child exited: null
capture(-1): pid (-1) must be non-negative

# measureAllocation
allocated=64 MB anonDelta=64 MB peak=510 MB

# captureCostVersusOpenFds
open fds=175 capture=1651 us status read=13 us
open fds=2175 capture=20606 us status read=15 us
Process.myPid()=0 host pid=13028
```

출력에서 알 수 있는 것:

- **RSS 분해가 정확히 맞는다.** KDoc 설명대로 `anon + file + shmem`이 `rss`와 정확히 같다. 상주 메모리가 약 430 MB인 JVM의 `vss`는 약 3 GB인데, KDoc이 이 값을 쓰지 말라고 경고하는 이유를 잘 보여 준다.
- **cgroup 값은 `-1`이다.** 리눅스 호스트에는 안드로이드 UID cgroup을 가리키는 디스크립터가 없다. 라이브러리 입장에서는 Android 17 이전 기기와 같은 모습이다.
- **변화량이 실제 할당을 따라간다.** 64 MiB를 할당하고 페이지를 건드리자 `anon + swap`이 64 MB 늘었다(API 24 실행에서는 65 MB). 최댓값은 테스트를 거칠수록 계속 커지는데, `VmHWM`은 리셋되지 않기 때문이다.
- **다른 프로세스와 오류.** 자식 프로세스는 읽을 수 있었다(호스트가 `/proc/<pid>`를 숨기지 않고, 테스트가 같은 사용자로 실행되기 때문이다). 자식이 종료된 뒤 `capture(pid)`는 `null`을 반환했다. 음수 pid는 예외를 던졌다.
- **Robolectric에서 `Process.myPid()`는 0을 반환했다.** 호스트 pid가 아니므로, 이 테스트에서 라이브러리는 pid 0만 "자기 자신"으로 취급한다. `capture()`는 0을 넘기므로 영향이 없다.

## 1.20.0의 주의점: 디스크립터 스캔이 반복된다

이 절은 마지막 테스트 때문에 있다. 열린 디스크립터가 175개일 때 `capture()`는 평균 약 1.7 ms가 걸렸다. `/proc/self/status`만 읽는 데는 13 µs였다. 디스크립터를 2,000개 더 열자 `capture()`는 약 20.6 ms로 늘었지만, status 읽기는 그대로였다. 즉 시간의 거의 전부가 디스크립터 스캔이고, 그 스캔이 호출할 때마다 다시 실행된다.

이유는 소스에 있다. 다음은 1.20.0 소스 jar의 `CgroupFdHolder` 일부다.

```kotlin
@Volatile private var cachedFd: Int = INVALID_C_GROUP_FD

val FD: Int
    get() =
        if (cachedFd == INVALID_C_GROUP_FD) {
            findCgroupFd(File("/proc/self/fd")).also { cachedFd = it }
        } else {
            cachedFd
        }
```

`INVALID_C_GROUP_FD`는 `-1`이다. 이 값이 "아직 찾아보지 않음"과 "찾아봤는데 없음" 두 가지 의미로 함께 쓰인다. cgroup 디스크립터가 없으면 캐시에 `-1`이 저장되고, 다음 호출에서 다시 스캔한다. 1.20.0 AAR의 `classes.jar`를 `javap`로 확인해 보니 getter가 `-1`(`iconst_m1`)과 비교하고 있었다. 배포된 바이너리가 소스와 일치한다.

현재 `androidx-main` 소스(2026년 12월 24일 확인)에는 별도의 `CGROUP_FD_UNINITIALIZED = -2` 센티널이 있고, 조회를 `synchronized`로 감싸며, 링크 대상이 앱 자신의 `uid_<uid>` 디렉터리와 정확히 같고 실제로 디렉터리인 경우만 받아들인다. 오늘 기준으로 이 변경이 들어간 릴리스는 나오지 않았다. Google Maven의 최신 `androidx.core`는 1.20.0이다.

다음은 측정한 기기 결과가 아니라 내 추론이다. KDoc에 따르면 cgroup 값은 Android 17이 필요하므로, 그보다 오래된 기기에서는 스캔이 아무것도 찾지 못하고 `capture()`마다 반복될 가능성이 높다. 폰에서의 비용은 열린 디스크립터 수와 `readlink` 속도에 달려 있고, 나는 그것을 측정하지 않았다. 위의 Robolectric 수치는 리눅스 호스트에서 나온 것이라 기기 수치가 아니다. 비용이 디스크립터 수에 따라 늘어난다는 것만 보여 준다. 몇 초에 한 번 샘플링하는 정도라면 아마 문제가 안 될 것이다. 프레임마다, 아이템마다 도는 루프라면 문제가 될 수 있다.

## 트레이드오프와 쓸 곳

- **추세를 보는 용도로 쓰고, 원인 분석용으로 쓰지 말자.** 익명 메모리가 64 MB 늘었다는 건 알려 주지만, 어떤 객체 때문인지는 알려 주지 않는다. 그건 여전히 힙 덤프나 프로파일러의 몫이다.
- **변화량은 `anonRssBytes + swapBytes`로 재자.** 라이브러리 샘플도 그렇게 한다. 측정 구간 중에 GC가 돌면 음수 변화량이 나올 수 있다. 샘플 주석에도 그렇게 적혀 있다.
- **`null`과 `-1`을 항상 처리하자.** `capture()`는 `null`을 반환할 수 있고, 각 프로퍼티는 `-1L`일 수 있다. KDoc은 `capture()`의 `null`이 "indicates a persistent error"라고 하므로, 재시도하지 말고 샘플링을 멈추는 편이 맞다.
- **메인 스레드 밖에서 부르자.** 문서의 규칙이 아니라 내 권장이다. `capture()`는 파일을 열고 읽으며, 1.20.0에서는 `/proc/self/fd`까지 나열할 수 있다.
- **보조 프로세스:** `capture(pid)`는 내 앱의 프로세스용이다. 다른 UID의 pid는 예외를 던지고, 종료된 pid는 `null`을 반환한다. 다른 프로세스에 대해서는 `vssBytes`가 `-1L`일 수 있다.
- **업그레이드 비용:** `core` 1.20.0은 compileSdk 37과 AGP 9.1.0 이상(AAR 메타데이터), `minSdk` 24를 요구한다.
- **검증하지 못한 것:** 기기나 에뮬레이터에서는 실행하지 않았다. 그래서 Android 17 cgroup 경로, `memory.stat` 폴백, 기기에서의 소요 시간은 소스만 보고 설명한 것이다.

## 정리

- `androidx.core` 1.20.0에 `MemorySnapshot.capture()`와 `capture(pid)`가 추가되었다. anon/file/shmem으로 나뉜 RSS, swap, 최댓값, VSS, 그리고 Android 17 이상에서는 프로세스와 UID cgroup 사용량을 모두 바이트 단위로 준다.
- `/proc/<pid>/status`와 cgroup 파일을 직접 읽는다. Binder 호출도, 호출 빈도 제한도 없어서 앱 안의 주기적인 텔레메트리에 맞다.
- 작업 비용은 `anonRssBytes + swapBytes`로 재고, 누수를 찾을 때 `vssBytes`는 무시하자.
- 1.20.0에서는 cgroup 조회 실패가 캐시되지 않아서 `capture()`마다 `/proc/self/fd`를 스캔한다. `androidx-main`의 수정이 릴리스될 때까지는 샘플링 빈도를 적당히 유지하자.

## 참고 자료

- androidx.core 릴리스 노트 (1.20.0: 2026년 12월 16일, 1.20.0-alpha01: 2026년 11월 18일): https://developer.android.com/jetpack/androidx/releases/core
- `MemorySnapshot` 레퍼런스 (Kotlin): https://developer.android.com/reference/kotlin/androidx/core/os/MemorySnapshot
- Google Maven, `androidx.core:core:1.20.0` (소스 jar, 같은 디렉터리에 AAR과 POM): https://dl.google.com/android/maven2/androidx/core/core/1.20.0/core-1.20.0-sources.jar
- androidx-main의 `MemorySnapshot.kt`: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/core/core/src/main/java/androidx/core/os/MemorySnapshot.kt
- androidx-main의 `MemorySnapshotSamples.kt`: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/core/core/samples/src/main/java/androidx/core/os/MemorySnapshotSamples.kt
- `ActivityManager.getProcessMemoryInfo` 레퍼런스: https://developer.android.com/reference/android/app/ActivityManager#getProcessMemoryInfo(int[])
- `Debug` 레퍼런스 (`getMemoryInfo`, `getPss`, `getRss`): https://developer.android.com/reference/android/os/Debug
