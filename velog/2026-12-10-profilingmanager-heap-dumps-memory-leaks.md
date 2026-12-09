---
title: "ProfilingManager 힙 덤프로 프로덕션 메모리 누수 잡기"
tags: [android, performance, memory, kotlin]
english_post: /blog/profilingmanager-heap-dumps-memory-leaks/
---

메모리 누수는 대부분 고치기는 쉬운데 찾기가 어렵다. 내 테스트 폰에서는 멀쩡하던 앱이 실제 사용자의 3GB 기기에서 6시간쯤 쓰이고 나면 `OutOfMemoryError`로 죽는다. 크래시 리포트에는 마침 그 순간 실패한 할당 하나만 찍혀 있고, 몇 시간 동안 힙을 채운 객체들은 보이지 않는다. LeakCanary는 디버그 빌드에서는 도움이 되지만 사용자 기기까지 볼 수는 없다. 릴리스 빌드에서 `Debug.dumpHprofData`를 호출하면 앱이 멈추고, 사용자 데이터까지 담긴 메모리 내용이 그대로 디스크에 쓰인다.

Android의 `ProfilingManager`가 이 빈틈을 메운다. 릴리스 빌드가 실제 사용자 기기에서 **Java 힙 덤프**(그리고 시스템 트레이스, 힙 프로파일, 스택 샘플)를 시스템에 요청할 수 있고, rate limiting과 개인정보 redaction은 플랫폼이 알아서 처리한다. 2026년 12월 7일 Android Developers Blog에 인도 물류 기업 Porter의 사례가 올라왔다. Porter는 수작업으로 몇 주씩 걸리던 누수를 이걸로 찾아냈고, P99 메모리 사용량 35.5% 감소, 사용자 체감 ANR 56% 감소, 주간 치명적 OOM 크래시 71.5% 감소를 보고했다(Porter 자체 Android vitals 수치이며, 글에서도 결과는 환경에 따라 다를 수 있다고 밝힌다).

이 글은 메모리 쪽에 집중한다. 필드에서 힙 덤프를 수집하는 두 가지 방법, 결과 파일을 받아 업로드하는 방법, rate limiter의 동작, Perfetto에서 결과를 여는 방법까지 차례로 살펴본다.

## 배경: ProfilingManager란

`android.os.ProfilingManager`는 **Android 15(API 레벨 35)**에서 추가된 시스템 서비스다. Profiling mainline 모듈(`com.google.android.profiling`)로 배포되기 때문에 OS 릴리스뿐 아니라 모듈 업데이트로도 수정 사항이 들어온다. 지원하는 프로파일 타입은 네 가지다.

| 타입 | 플랫폼 상수 | AndroidX 빌더 | 파일 확장자 |
|---|---|---|---|
| 시스템 트레이스 | `PROFILING_TYPE_SYSTEM_TRACE` (4) | `SystemTraceRequestBuilder` | `.perfetto-trace` |
| Java 힙 덤프 | `PROFILING_TYPE_JAVA_HEAP_DUMP` (1) | `JavaHeapDumpRequestBuilder` | `.perfetto-java-heap-dump` |
| 힙 프로파일 | `PROFILING_TYPE_HEAP_PROFILE` (2) | `HeapProfileRequestBuilder` | `.perfetto-heap-profile` |
| 스택 샘플링 | `PROFILING_TYPE_STACK_SAMPLING` (3) | `StackSamplingRequestBuilder` | `.perfetto-stack-sample` |

캡처를 시작하는 방법은 두 가지다.

- **앱 주도 프로파일링(Android 15+).** 캡처할 가치가 있다고 판단한 시점에 앱 코드가 `requestProfiling`을 호출한다.
- **트리거 기반 프로파일링(Android 16+).** `addProfilingTriggers`로 관심 있는 시스템 이벤트를 등록해 두면, 그 이벤트가 일어날 때 시스템이 프로파일을 캡처한다. 메모리 관점에서 중요한 건 **Android 17(API 레벨 37)**에 추가된 **`TRIGGER_TYPE_OOM`**이다. 앱에서 처리되지 않은 `OutOfMemoryError`가 발생하면 Java 힙 덤프를 캡처해 준다.

## ProfilingManager 힙 덤프는 HPROF와 무엇이 다른가

사용자 기기에서 돌려도 안전한 이유는 두 가지 설계 덕분이다.

- **앱을 멈추지 않는다.** 시스템이 프로세스를 copy-on-write 방식으로 fork하고, 그 복제본에서 힙을 덤프한다.
- **내용이 아니라 그래프를 기록한다.** `.perfetto-java-heap-dump` 파일에는 클래스, 인스턴스 크기, 참조(필드 이름 포함), GC root가 담긴다. primitive 필드 값, 문자열 내용, `byte[]` 같은 primitive 배열의 실제 데이터는 빠진다. 30MiB짜리 `byte[]`를 어떤 `Activity`가 잡고 있는지는 보이지만, 그 안에 뭐가 들었는지는 보이지 않는다. 개인정보도 보호되고 파일도 작아진다.

요구 사항이 하나 있다. 릴리스 빌드에서 Java 힙 덤프를 캡처하려면 앱이 시스템에 의해 **profileable**해야 한다. 매니페스트에 `<profileable android:enabled="false" />`를 명시하지 않았다면 기본값이 profileable이다.

## 방법 1: 힙 사용량이 계속 높으면 앱이 직접 힙 덤프 요청

Porter에게 가장 쓸모 있던 신호는 시스템 트리거가 아니었다. 이들은 10~15초마다 `Runtime.totalMemory()`, `freeMemory()`, `maxMemory()`를 확인해서, Java 힙 사용량이 설정한 임계값을 *계속* 넘으면 힙 덤프를 요청했다. 이렇게 하면 누수가 OOM으로 터지기 전, 커지는 도중에 잡을 수 있다. `TRIGGER_TYPE_OOM`이 없는 Android 15, 16에서도 동작한다.

AndroidX Core 헬퍼(`androidx.core:core` 1.15.0 이상, 현재 stable은 1.19.1)를 쓰면 요청 코드가 짧아진다.

```kotlin
// build.gradle.kts: compileSdk = 37
// implementation("androidx.core:core:1.19.1")
// implementation("androidx.work:work-runtime:2.12.0")

import android.content.Context
import android.os.Build
import android.os.ProfilingResult
import android.util.Log
import androidx.annotation.RequiresApi
import androidx.core.os.JavaHeapDumpRequestBuilder
import androidx.core.os.requestProfiling
import java.util.concurrent.Executors
import java.util.function.Consumer
import kotlinx.coroutines.*

@RequiresApi(Build.VERSION_CODES.VANILLA_ICE_CREAM) // API 35
class HeapWatchdog(
    private val appContext: Context,
    private val scope: CoroutineScope,
    private val thresholdRatio: Double = 0.85,  // illustrative values:
    private val samplesRequired: Int = 3,       // tune them from your
    private val intervalMs: Long = 15_000,      // own vitals data
) {
    private val callbackExecutor = Executors.newSingleThreadExecutor()

    fun start(): Job = scope.launch(Dispatchers.Default) {
        var samplesOver = 0
        while (isActive) {
            val rt = Runtime.getRuntime()
            val used = rt.totalMemory() - rt.freeMemory()
            val ratio = used.toDouble() / rt.maxMemory()

            samplesOver = if (ratio >= thresholdRatio) samplesOver + 1 else 0
            if (samplesOver >= samplesRequired) {
                requestHeapDump(ratio)
                return@launch // at most one request per process
            }
            delay(intervalMs)
        }
    }

    private fun requestHeapDump(ratio: Double) {
        val request = JavaHeapDumpRequestBuilder()
            .setTag("heap-high") // returned by ProfilingResult.getTag()
            .build()

        // The upload is handled by the global listener (see below), which
        // also receives this result. Here we only log failures.
        requestProfiling(appContext, request, callbackExecutor, Consumer { result ->
            if (result.errorCode != ProfilingResult.ERROR_NONE) {
                Log.w("HeapWatchdog", "heap dump at ${"%.2f".format(ratio)} failed: " +
                    "${result.errorCode} ${result.errorMessage}")
            }
        })
    }
}
```

이 스케치에 대해 몇 가지 덧붙이면:

- 임계값과 샘플 횟수는 예시일 뿐 권장값이 아니다. Porter는 이 값들을 서버에서 바꿀 수 있게 해 두었다.
- `maxMemory()`는 관리되는 Java 힙의 한도다. 이 watchdog은 네이티브 메모리를 보지 못한다. 그래도 Porter의 경우 Java 쪽 누수를 고치자 네이티브 메모리도 크게 줄었다. 누수된 `Activity`, `MapView`, `WebView` 객체가 큰 네이티브 할당을 붙잡고 있었기 때문이다.
- `return@launch`는 같은 프로세스에서 다시 요청하지 않게 막는다. 어차피 시스템이 rate limit을 걸지만, 반복 요청으로 quota를 낭비할 이유는 없다.

## 방법 2: Android 17+의 `TRIGGER_TYPE_OOM`

API 37 이상에서는 시스템에 맡길 수 있다. 트리거를 한 번 등록해 두면, 처리되지 않은 `OutOfMemoryError`가 발생했을 때 시스템이 크래시 난 프로세스의 Java 힙 덤프를 새로 캡처한다. 그 순간 앱은 죽어 가고 있으므로, 시스템이 백그라운드에서 캡처를 마무리하고 **결과를 큐에 넣어 둔다**. 결과는 다음에 앱이 실행되어 전역 리스너를 등록할 때 전달된다.

```kotlin
import android.os.ProfilingManager
import android.os.ProfilingTrigger

@RequiresApi(Build.VERSION_CODES.CINNAMON_BUN) // API 37
fun enableOomTrigger(context: Context) {
    val pm = context.getSystemService(ProfilingManager::class.java) ?: return
    val oom = ProfilingTrigger.Builder(ProfilingTrigger.TRIGGER_TYPE_OOM)
        .setRateLimitingPeriodHours(24) // per-trigger cooldown; default is 12 h
        .build()
    pm.addProfilingTriggers(listOf(oom))
}

@RequiresApi(Build.VERSION_CODES.CINNAMON_BUN)
fun disableOomTrigger(context: Context) {
    context.getSystemService(ProfilingManager::class.java)
        ?.removeProfilingTriggersByType(intArrayOf(ProfilingTrigger.TRIGGER_TYPE_OOM))
}
```

실수하기 쉬운 부분:

- **트리거는 유지된다.** 앱 재시작이나 재부팅 후에도, 직접 제거하거나 앱이 삭제될 때까지 남아 있다. 기기가 샘플링 대상 그룹에서 빠지거나 플래그를 끌 때는 `removeProfilingTriggersByType`이나 `clearProfilingTriggers`를 호출해야 한다. `addProfilingTriggers`를 다시 호출하지 않는 것만으로는 꺼지지 않는다.
- **크래시 핸들러는 기본 핸들러로 위임해야 한다.** `TRIGGER_TYPE_OOM`은 기본 uncaught exception handler를 통해 시스템에 크래시를 알리고 캡처가 끝나기를 기다린다. 커스텀 `Thread.UncaughtExceptionHandler`를 설치했다면 직접 프로세스를 종료하지 말고 기본 핸들러를 호출해야 한다. 그러지 않으면 힙 덤프가 캡처되지 않는다.
- **트리거별 쿨다운.** `setRateLimitingPeriodHours`는 시스템 제한과 별도로, 해당 트리거의 결과 사이에 둘 최소 간격을 정한다. 지정하지 않으면 기본값은 12시간이고, `0`이면 앱 쪽 쿨다운을 쓰지 않는다.

## 결과 받기: 전역 리스너 하나를 매 실행마다 등록

트리거 기반 결과는 `registerForAllProfilingResults`로 등록한 리스너로**만** 전달된다. 이 리스너는 앱 주도 결과도 받고, 크래시로 죽은 이전 프로세스의 큐에 쌓인 결과도 이 리스너를 통해 들어온다. 트리거는 유지되지만 리스너는 유지되지 않으므로 앱이 시작될 때마다 등록해야 한다. 공식 문서는 콜드 스타트를 늦추지 않도록 시작이 끝난 뒤 백그라운드 executor에서 등록하라고 권한다.

```kotlin
import android.app.Application
import androidx.work.*

class MyApp : Application() {
    private val appScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)

    override fun onCreate() {
        super.onCreate()
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.VANILLA_ICE_CREAM) return

        appScope.launch {
            val pm = getSystemService(ProfilingManager::class.java) ?: return@launch
            pm.registerForAllProfilingResults(Executors.newSingleThreadExecutor()) { result ->
                if (result.errorCode == ProfilingResult.ERROR_NONE) {
                    enqueueProfileUpload(result.resultFilePath!!, result.triggerType, result.tag)
                }
            }

            val inCohort = isInMemoryProfilingCohort() // your remote config
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.CINNAMON_BUN) {
                if (inCohort) enableOomTrigger(this@MyApp) else disableOomTrigger(this@MyApp)
            }
            if (inCohort) HeapWatchdog(this@MyApp, appScope).start()
        }
    }

    private fun enqueueProfileUpload(path: String, triggerType: Int, tag: String?) {
        val request = OneTimeWorkRequestBuilder<ProfileUploadWorker>()
            .setConstraints(
                Constraints.Builder()
                    .setRequiredNetworkType(NetworkType.UNMETERED)
                    .setRequiresCharging(true)
                    .build()
            )
            .setInputData(workDataOf("path" to path, "trigger" to triggerType, "tag" to tag))
            .build()
        // Unique by path so a result delivered twice is uploaded once.
        WorkManager.getInstance(this)
            .enqueueUniqueWork("profile-$path", ExistingWorkPolicy.KEEP, request)
    }
}
```

공식 업로드 가이드는 여기에 `setRequiresDeviceIdle(true)`도 추가한다. Porter는 충전과 유휴 상태 조건을 선택 사항으로 두었다. Worker는 파일을 압축해 업로드하고 삭제한다.

```kotlin
import java.io.File
import java.util.zip.GZIPOutputStream

class ProfileUploadWorker(ctx: Context, params: WorkerParameters) :
    CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        val file = File(inputData.getString("path") ?: return@withContext Result.failure())
        if (!file.exists()) return@withContext Result.success() // already cleaned up

        val gz = File(applicationContext.cacheDir, file.name + ".gz")
        file.inputStream().use { input ->
            GZIPOutputStream(gz.outputStream()).use { input.copyTo(it) }
        }
        val ok = uploadToBackend( // your HTTP client / cloud SDK
            gz,
            inputData.getInt("trigger", 0),
            inputData.getString("tag"),
        )
        gz.delete()
        if (ok) { file.delete(); Result.success() } else Result.retry()
    }
}
```

`isInMemoryProfilingCohort()`와 `uploadToBackend()`는 직접 구현할 부분을 나타내는 placeholder다. `CoroutineWorker`와 `OneTimeWorkRequestBuilder`/`workDataOf` 헬퍼는 WorkManager가 `work-runtime-ktx`에서 옮긴 이후로 메인 `work-runtime` 아티팩트에 들어 있다.

문서에 나온 규칙 두 가지는 다시 강조할 만하다.

- **파일 이름을 파싱하지 말자.** `getResultFilePath()`, `getTriggerType()`, `getTag()`를 쓰자. 이름 규칙은 이미 한 번 바뀌었다(2026년 8월 모듈 릴리스에서 밀리초, `_uid-<uid>` 접미사, 트리거 타입 표시가 추가됐다). 파일은 `/data/user/0/<package>/files/profiling/`에 저장된다.
- **업로드 후에는 삭제하자.** 최근 모듈 버전은 전달된 지 5일이 지난 파일을 지워 주지만, 이 정리는 새 결과가 전달될 때만 돈다. 아직 전달되지 않은 큐의 결과는 최대 7일까지 보관된 뒤 버려진다.

## Rate limit: "거절"을 전제로 설계하기

캡처는 비용이 크기 때문에 `ProfilingManager`는 시간 창(rolling window) 단위로 두 가지 수준의 quota를 관리한다.

- **프로세스:** 앱별 quota로, 모든 앱에 똑같이 주어진다. 이를 넘으면 `ERROR_FAILED_RATE_LIMIT_PROCESS`가 온다.
- **시스템:** 기기 전체 앱이 함께 쓰는 quota다. 내 앱이 자기 몫을 다 쓰지 않았어도 `ERROR_FAILED_RATE_LIMIT_SYSTEM`으로 실패할 수 있다.

앱 주도 요청은 실패하더라도 항상 오류 코드가 담긴 `ProfilingResult`를 받는다. 트리거는 다르다. 트리거가 제한에 걸리면 시스템은 조용히 버리고 리스너는 호출되지 않는다. 문서는 앱 안에서 quota를 예측하려 하지 말라고 조언한다. 대신 서버에서 양을 조절하자. 세션 중 작은 무작위 비율에서만 프로파일링을 켜고, 조사 중인 그룹(예: OOM 비율이 높은 저사양 기기)을 겨냥하고, 사용자 그룹별로 다른 트리거를 배정해서 자주 발생하는 트리거가 드문 트리거에 필요한 quota까지 써 버리지 않게 하자.

## 로컬 테스트

테스트 기기에서는 제한을 끄고 adb로 캡처를 발생시킬 수 있다.

```shell
# Let app-driven requestProfiling calls through (testing only)
adb shell device_config put profiling_testing rate_limiter.disabled true

# Android 16+ with a recent Profiling module: on-demand heap dump (type 1)
adb shell cmd profiling_service request-profiling 1 com.example.myapp

# Register and simulate the OOM trigger (trigger type 7)
adb shell cmd profiling_service add-trigger 7 com.example.myapp
adb shell cmd profiling_service trigger 7 com.example.myapp

# Inspect throttles, registered triggers and queued results
adb shell dumpsys profiling_service

# Clean up afterwards
adb shell device_config delete profiling_testing rate_limiter.disabled
```

`request-profiling`으로 얻은 결과는 전역 리스너로만 전달된다. 전역 리스너를 등록해야 하는 이유가 하나 더 있는 셈이다.

## 덤프 분석하기

릴리스 빌드의 힙 덤프에는 R8로 난독화된 이름이 들어 있다. Perfetto의 `trace_processor`로 각 덤프를 그 빌드의 `mapping.txt`와 함께 묶자.

```shell
trace_processor bundle \
  --proguard-map /path/to/mapping.txt \
  profile_trigger-type-7_<datetime>_uid-<uid>.perfetto-java-heap-dump \
  deobfuscated_oom.tar
```

만들어진 `.tar`를 [Perfetto UI](https://ui.perfetto.dev/)에서 열고 **Heapdump Explorer**를 선택한 뒤, measure를 object size로 두고 flame graph를 보면 된다. 공식 OOM 사례 연구가 전형적인 패턴을 보여 준다. 싱글톤 `StatsReporter`의 리스너 리스트가 이미 destroy된 `Activity` 8개를 붙잡고 있고, 각 인스턴스는 30MiB 버퍼를 갖고 있었다. 하나만 있어야 할 클래스의 살아 있는 인스턴스 수가 보통 결정적인 단서다. 해결책은 익숙한 그것, `onDestroy`에서 등록을 해제하는 것이다.

Porter의 누수는 그보다 찾기 어려웠다. 하나는 `suspendCancellableCoroutine`으로 감싼 위치 요청이었다. 절대 취소되지 않는 `CancellationToken`을 쓰는 바람에 대기 중인 GMS `Task`가 `MainActivity` 인스턴스 25개를 붙잡고 있었다. 다른 하나는 WorkManager worker를 끝없이 다시 enqueue하던 서드파티 SDK로, worker 두 개가 만든 객체가 Java 힙의 거의 65%를 차지했다. 둘 다 OOM 스택 트레이스로는 드러나지 않았을 문제다. 덤프가 많아지자 Porter는 전날 수집된 덤프를 난독화 해제하고, 메모리를 가장 많이 잡고 있는 클래스와 참조 체인을 Slack에 올리는 일일 작업을 돌렸다.

## 트레이드오프와 한계

- **API 레벨.** 앱 주도 힙 덤프는 Android 15, `TRIGGER_TYPE_OOM`은 Android 17이 필요하다. 그 아래 기기에서는 아무것도 얻을 수 없으니 기존 크래시 리포팅은 유지하자.
- **보장되지 않는다.** rate limit과, 일부 트리거의 경우 백그라운드 트레이스 일정 때문에 모든 이벤트가 아니라 일부 샘플만 얻는다. Porter의 조언처럼 vitals와 크래시 클러스터로 먼저 가설을 세우고, 덤프는 그 가설을 확인하는 증거로 쓰자.
- **Java 힙만 본다.** 힙 덤프는 관리 객체(그리고 `NativeAllocationRegistry`로 등록된 네이티브 메모리)를 보여 준다. 네이티브 할당은 힙 프로파일(`PROFILING_TYPE_HEAP_PROFILE`)로 봐야 한다.
- **프로세스 하나.** 힙 덤프는 패키지 전체가 아니라 프로세스 하나를 대상으로 한다. `TRIGGER_TYPE_OOM`이면 크래시 난 프로세스다. 멀티 프로세스 앱에서 앱이 직접 요청하는 경우, API 레퍼런스는 호출한 프로세스가 대상이라고 설명한다.
- **파이프라인은 직접 만들어야 한다.** 업로드, 저장, 난독화 해제, 보관 기간은 모두 직접 챙겨야 한다. 직접 만들기 싫다면, Porter 글에 따르면 Datadog, Firebase Crashlytics, Measure.sh, Sentry가 ProfilingManager를 지원한다.

## 정리

- `ProfilingManager`를 쓰면 릴리스 빌드에서도 앱을 멈추지 않고, 개인정보가 redaction된 Java 힙 덤프를 실제 기기에서 받을 수 있다.
- Android 15+에서는 힙 사용량이 계속 높을 때 직접 덤프를 요청하고, Android 17+에서는 `TRIGGER_TYPE_OOM`을 추가해 OOM 크래시 순간의 힙을 캡처하자.
- `registerForAllProfilingResults`는 매 실행마다 등록하자. 트리거 결과와 크래시로 죽은 프로세스의 큐에 쌓인 결과는 이 경로로만 들어온다.
- 트리거는 재시작 후에도 유지된다. 기기가 대상 그룹에서 빠지면 제거하고, 커스텀 크래시 핸들러가 기본 핸들러로 위임하는지 확인하자.
- 제한에 걸리는 것을 전제로 서버에서 양을 조절하고, unmetered 네트워크에서 업로드하고, 업로드 후에는 파일을 지우자.
- `trace_processor bundle --proguard-map`으로 난독화를 풀고, Perfetto의 Heapdump Explorer에서 참조 체인을 읽자.

*참고: 코드는 공식 ProfilingManager 가이드와 API 레퍼런스(compileSdk 37, androidx.core 1.19.1, WorkManager 2.12.0)를 따랐지만 이 글을 위해 컴파일해 보지는 않았다. `HeapWatchdog`와 그 임계값, `isInMemoryProfilingCohort()`, `uploadToBackend()`는 필자가 만든 예시이며 공식 API가 아니다.*

## References

- How Porter cut user-perceived ANRs by 56% and memory use by 35% with ProfilingManager (Dec 7, 2026): https://developer.android.com/blog/posts/porter-cut-anrs-memory-use-profiling-manager
- ProfilingManager overview: https://developer.android.com/topic/performance/tracing/profiling-manager/overview
- App-driven profiling (incl. Java heap dumps): https://developer.android.com/topic/performance/tracing/profiling-manager/how-to-capture
- Trigger-based profiling: https://developer.android.com/topic/performance/tracing/profiling-manager/trigger-based-capture
- Rate limiting and collection behavior: https://developer.android.com/topic/performance/tracing/profiling-manager/will-my-profile-always-be-collected
- Retrieve and upload profiles: https://developer.android.com/topic/performance/tracing/profiling-manager/upload-worker
- Retrieve and analyze profiles (heap dump vs HPROF): https://developer.android.com/topic/performance/tracing/profiling-manager/retrieve-and-analyze
- Case study: Debug an OOM crash: https://developer.android.com/topic/performance/tracing/profiling-manager/debugging-oom-example
- Debug commands for local profiling: https://developer.android.com/topic/performance/tracing/profiling-manager/debug-mode
- Profiling module release notes: https://developer.android.com/topic/performance/tracing/profiling-manager/release-notes
- `ProfilingManager` reference: https://developer.android.com/reference/android/os/ProfilingManager
- `ProfilingResult` reference: https://developer.android.com/reference/android/os/ProfilingResult
- `ProfilingTrigger` and `ProfilingTrigger.Builder` reference: https://developer.android.com/reference/android/os/ProfilingTrigger
- `JavaHeapDumpRequestBuilder` (androidx.core): https://developer.android.com/reference/kotlin/androidx/core/os/JavaHeapDumpRequestBuilder
- AndroidX Core release notes: https://developer.android.com/jetpack/androidx/releases/core
- WorkManager release notes: https://developer.android.com/jetpack/androidx/releases/work
- `<profileable>` manifest element: https://developer.android.com/guide/topics/manifest/profileable-element
- Perfetto symbolization and deobfuscation: https://perfetto.dev/docs/learning-more/symbolization
