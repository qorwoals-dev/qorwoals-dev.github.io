---
title: "ART의 시간 기반 GC 트리거 들여다보기: Android 17 소스로 읽는 제곱근 규칙"
tags: [android, art, garbage-collection, performance]
english_post: /blog/art-time-based-gc-triggering-square-root-rule/
---

2026년 12월 17일 Android Developers Blog에 Richard Uhler가 Android Runtime(ART)의 **시간 기반 가비지 컬렉션 트리거링**(time-based garbage collection triggering)에 대한 긴 글을 올렸다. ART가 *언제* 가비지를 수집할지 정하는 방식을 바꾸고 있다는 내용이다. 이 변경은 Android 18 이상에서 기본으로 켜질 예정이고, `targetSdk`와 상관없이 모든 앱에 적용된다. Android 17을 쓰는 Pixel 기기에서는 이미 동작하고 있다.

앱 개발자 입장의 체크리스트는 12월 12일 글에서 짧게 다뤘다(`System.gc()` 호출을 없애고, `Runtime.totalMemory()`를 "사용 중인 메모리"로 읽지 말 것). 이번 글은 동작 원리를 다룬다. AOSP에서 트리거의 C++ 소스를 읽고, 핵심 부분을 작은 Kotlin 모델로 옮겨 JVM에서 돌려 봤다. 목표는 한 가지 아이디어를 제대로 이해하는 것이다. **시간 기반 트리거는 힙이 할당 속도의 제곱근에 비례해 커지도록 허용하고, 그 덕분에 GC CPU와 낭비되는 메모리가 균형을 이룬다.**

## 버전과 실행한 것

| 항목 | 버전 |
|---|---|
| 읽은 ART 소스 | AOSP `platform/art`, 브랜치 `android17-qpr2-release`(커밋 `17abc0e`, 2026년 9월 13일). 태그 `android-17.0.0_r1`과도 비교 |
| 읽은 프레임워크 소스 | `platform/frameworks/base`, 브랜치 `android17-qpr2-release`(커밋 `008444a`) |
| Kotlin 컴파일러 | 2.5.0 (`-Werror`) |
| JDK | OpenJDK 21.0.13 |

Kotlin 모델은 ART가 아니라 내가 만든 것이다. `TimeBasedGcTrigger` 클래스 하나를 단순화해서 옮긴 것이고, 숫자는 아래에 밝힌 가정에서 나온다. 실제 기기나 에뮬레이터에서는 아무것도 돌리지 않았다. Android 18 빌드는 내가 읽은 Android 17 QPR2 소스와 다를 수 있다.

## 배경: 기존 트리거는 목표 footprint다

이 변경 전까지 ART는 **utilization 기반** 트리거를 썼다. GC가 끝날 때마다 다음 GC가 시작될 힙 크기인 *target footprint*를 정한다. 아래는 블로그의 의사코드를 압축한 것이고, 값은 블로그가 든 6 GB 폰 예시다.

```text
delta = bytes_allocated × (1.0 / heaptargetutilization − 1.0)
delta = min(delta, heapmaxfree)        # e.g. 32 MB
delta = max(delta, heapminfree)        # e.g. 8 MB
if foreground:
  delta = delta × (1 + foreground-heap-growth-multiplier)
target_footprint = min(bytes_allocated + delta, growth_limit)
```

튜닝 노브가 일곱 개다(`heapsize`, `heapgrowthlimit`, `heapstartsize`, `heaptargetutilization`, `heapminfree`, `heapmaxfree`, foreground 배수). 기기 제조사가 RAM 등급별로 값을 정한다. 블로그는 4 GB·6 GB 기기용 레퍼런스 설정이 2019년에 만들어졌고, 그 뒤로 12 GB나 16 GB 기기용 설정은 추가되지 않았다고 지적한다.

이 공식에는 시간이 전혀 들어가지 않는다. 그래서 두 가지 문제가 생긴다.

1. **한 사이클의 가비지 양이 할당 속도와 무관하다.** live 힙이 100 MB인 백그라운드 앱은 `heapmaxfree`에 걸려서 32 MB를 할당할 때마다 수집한다. 할당이 32배 빨라지면 수집도 32배 자주 한다.
2. **유휴 앱은 가비지를 계속 들고 있다.** 앱이 한 번 몰아서 할당한 뒤 target footprint 바로 아래에서 멈추면 GC를 일으키는 것이 아무것도 없다. 일부 앱은 주기적으로 `System.gc()`를 호출해서 이를 피했다. 그런데 이 호출은 비싼 full·compacting 컬렉션이다.

## 시간 기반 규칙

새 트리거는 두 비용의 균형을 맞춘다.

- **CPU:** GC가 CPU 하나에서 차지하는 비율. GC 한 번의 비용을 GC 간격으로 나눈 값이다.
- **메모리:** 잠재적으로 도달 불가능한 객체가 *기기 전체* RAM에서 차지하는 비율.

ART는 이 두 비율이 같아지는 시점에 수집한다. 블로그의 예시는 30초마다 200 ms짜리 GC(CPU의 약 0.67%)와 8 GB 기기에서 60 MB의 가비지(RAM의 약 0.73%)다. 이 경우 ART는 조금 더 일찍 수집하고, 두 값은 각각 약 0.7%에서 맞춰진다.

실제로는 이것이 *면적*에 대한 임계값이 된다. 가비지가 일정한 속도로 쌓이면 "마지막 GC 이후 할당된 바이트"를 시간에 따라 그린 그래프는 삼각형이 된다. ART는 이 삼각형의 면적이 다음 값에 도달하면 수집한다.

```text
threshold = 0.5 × cpu_cost_of_gc × total_device_memory
```

왜 제곱근이 나오는지 보자. 앱의 할당 속도를 `r`, GC 한 번의 비용을 `C`, 기기 RAM을 `M` 바이트라고 하자. 시간 `t` 뒤 삼각형의 면적은 `0.5 · r · t²`이다. 이것을 `0.5 · C · M`과 같다고 놓으면 다음을 얻는다.

```text
t       = sqrt(C · M / r)          # time between GCs
garbage = r · t = sqrt(C · M · r)  # heap growth before each GC
C / t   = garbage / M = sqrt(C · r / M)
```

마지막 줄이 균형 조건이다. 트리거 시점에서 CPU 비율과 메모리 비율이 같다. 한 사이클의 가비지는 고정값이 아니라 √r에 비례해 늘어난다. 블로그가 인용한 Kirisame, Shenoy, Panchekha의 논문 "Optimal Heap Limits for Reducing Browser Memory Use"(OOPSLA 2022)는 이 "제곱근" 힙 한도 규칙을 유도하고, 주어진 총 GC 시간에 대해 여러 힙의 총 메모리를 최소화한다는 것을 보인다. 힙끼리 서로 통신할 필요도 없다. 여러 프로세스가 폰 하나의 RAM을 나눠 쓰는 Android에 잘 맞는 성질이다.

## 소스가 실제로 하는 일

로직은 QPR2 브랜치의 `runtime/gc/time_based_gc_trigger.cc`에 있다. `android-17.0.0_r1` 태그에서는 같은 로직이 아직 `heap.cc` 안에 들어 있었다. 알아 둘 만한 부분은 다음과 같다.

**임계값은 GC마다 다시 정해진다.** `GcCompleted()`는 `time_based_gc_threshold_ = time_based_gc_threshold_factor_ * gc_cost_ms`로 설정한다. factor는 `total_memory_kb / memory_gc_cost_factor`다. `time_based_gc_triggering_via_integral` 플래그가 켜져 있으면 cost factor를 먼저 두 배로 하는데, 블로그 공식의 0.5가 여기서 나온다. `gc_cost_ms`는 방금 끝난 GC의 *측정된 스레드 CPU 시간*이다. ART가 빨라지거나 기기 RAM이 커지면 누가 튜닝 파일을 고치지 않아도 트리거가 알아서 따라간다.

**노브는 하나다.** `memory_gc_cost_factor` 기본값은 `1.0`(`kDefaultMemoryGcCostFactor`)이다. `AndroidRuntime.cpp`에서 시스템 프로퍼티 `dalvik.vm.heap-memory-gc-cost-factor`는 `-XX:HeapMemoryGcCostFactor`로, `dalvik.vm.enable_time_based_gc_trigger`는 `-XX:EnableTimeBasedGcTrigger`로 연결된다. 후자의 내장 기본값은 `false`다. `runtime.cc`는 kill switch인 `persist.device_config.runtime_native_boot.force_disable_time_based_gc_trigger`도 확인한다. 이 스위치들로 기기마다 기능을 켜고 끌 수 있다.

**진행도는 적분이다.** integral 플래그가 켜져 있으면 `TimeIntegral::AddSample()`이 샘플링할 때마다 `elapsed_ms × kb_allocated_since_gc`를 더한다. 플래그가 꺼져 있으면 진행도는 그냥 `kb_since_gc × ms_since_gc`다. 할당 속도가 일정하면 임계값이 절반이 된 것과 삼각형 면적이 절반인 것이 서로 상쇄된다. 그래서 두 방식은 같은 순간에 트리거되고, 내 모델도 이를 재현한다.

**시간만으로 트리거할 때는 예약된 heap task를 쓴다.** 앱이 할당을 멈추면 임계값을 확인할 할당도 더 이상 없다. 그래서 ART는 `HeapTaskDaemon` 스레드에 `TimeBasedGcThresholdCheckTask`를 예약한다. 할당할 때마다 다시 예약하면 매번 락을 잡아야 하므로, 일부러 더 이른 시점에 예약한다. 앱이 여전히 할당 중이면 다음 확인은 `sqrt(time_since_gc × time_to_threshold)` 시점에 잡힌다. 지금 속도가 유지될 때 임계값에 닿는 시점이다(유도 과정은 소스 주석에 있다). 확인 간격은 최소 10 ms로 제한된다. 시간만으로 일어난 트리거는 `PureTimeGcRequested` 트레이스 섹션으로 보인다.

**growth limit 보호 장치.** 이제 몰아서 할당하는 동안 힙이 더 커질 수 있으므로, 힙이 growth limit까지 남은 거리의 25%를 지날 때마다 트리거가 할당 속도를 샘플링한다. 한도에 닿을 때까지의 예상 시간이 예상 GC 소요 시간에 가까워지면 `ProactiveGcRequested` 컬렉션을 요청한다. 예상 소요 시간은 마지막 GC, young GC 평균, full GC 평균 CPU 시간 중 가장 큰 값이다. `concurrent_start_bytes`는 최후의 안전장치로 남아 있다.

**young과 full의 선택은 처리량 비교다.** young GC가 끝나면 소스는 `(X − Ny)/Ey > (X − Nf)/Ef`를 `X`에 대해 푼다. `Ny`와 `Nf`는 마지막 GC 이후와 마지막 full GC 이후 살아남은 바이트이고, `Ey`와 `Ef`는 young GC와 full GC의 평균 CPU 비용이다. `X`가 그보다 작으면 full GC가 밀리초당 더 많이 회수할 것으로 보고 full GC를 요청한다. 이때 진행도에 페널티도 더한다. full GC만 볼 수 있는 가비지를 반영하기 위해서다.

**`totalMemory()`는 growth limit이 된다.** `heap.cc`에서 트리거가 켜져 있으면 concurrent GC가 끝날 때마다 `SetIdealFootprint(growth_limit_)`를 호출한다. 소스 주석에 따르면 이것은 넉넉한 fallback이고 "for use in things like GetTotalMemory", 즉 GetTotalMemory 같은 곳에 쓰이는 값이다. `GetTotalMemory()`는 `max(target_footprint_, bytes_allocated)`를 반환하므로, 블로그 설명대로 `Runtime.totalMemory()`는 대략 growth limit을 보고한다. `totalMemory() - freeMemory()`는 여전히 할당된 바이트와 같다.

**시작 시에는 여전히 특별한 경로가 있다.** 블로그는 시간 기반 트리거에서는 첫 컬렉션을 특별히 처리할 *필요가 없다*고 말한다. 그런데 QPR2 소스에서는 fork 직후 코드가 여전히 앱 실행 시 footprint를 growth limit까지 올리고 축소 task를 예약한다. 또 `time_based_gc_trigger_.Reset()`을 호출하기 때문에 첫 GC가 끝날 때까지 `IsActive()`는 `false`를 반환한다. 즉 첫 컬렉션은 여전히 예전 방식으로 트리거되고, 그 뒤부터 시간 기반 규칙이 넘겨받는다.

## 실행해 볼 수 있는 모델

동작을 직접 보려고 `TimeBasedGcTrigger`의 핵심(integral 방식)과 블로그의 utilization 의사코드를 Kotlin으로 옮겼다. 작게 유지하려고 young/full 휴리스틱, growth limit 보호 장치, 네이티브 할당은 뺐다. 모델의 가정은 다음과 같다. 백그라운드 앱, 100 MiB로 고정된 live 힙, 가비지를 즉시 전부 해제하는 GC, GC 한 번에 50 ms CPU(가정값), 8 GiB 기기. utilization 쪽은 블로그의 6 GB 예시 노브 값을 쓴다.

```kotlin
// A simplified JVM model of two ART GC triggering policies.
// Time-based part follows TimeBasedGcTrigger (AOSP art, android17-qpr2-release),
// "via integral" variant, without the young/full heuristics or growth-limit sampling.
import kotlin.math.max
import kotlin.math.min

const val MB = 1024L // the model counts in KB

// ---- Utilization-based policy (pseudocode from the Android Developers Blog) ----
class UtilizationTrigger(
    private val targetUtilization: Double = 0.5, // heaptargetutilization
    private val minFreeKb: Long = 8 * MB,          // heapminfree
    private val maxFreeKb: Long = 32 * MB,         // heapmaxfree
    private val growthLimitKb: Long = 256 * MB,    // heapgrowthlimit
) {
    var targetFootprintKb = 0L
        private set

    fun gcCompleted(liveKb: Long) {
        var delta = (liveKb * (1.0 / targetUtilization - 1.0)).toLong()
        delta = min(delta, maxFreeKb)
        delta = max(delta, minFreeKb)
        targetFootprintKb = min(liveKb + delta, growthLimitKb) // background app: no multiplier
    }

    fun shouldGc(heapKb: Long) = heapKb >= targetFootprintKb
}

// ---- Time-based policy (port of the core of TimeBasedGcTrigger) ----
class TimeBasedTrigger(totalMemoryKb: Double, memoryGcCostFactor: Double = 1.0) {
    // ComputeTimeBasedGcThresholdFactor(): the integral variant doubles the cost factor.
    private val thresholdFactor = (totalMemoryKb / (memoryGcCostFactor * 2.0)).toLong()
    private var threshold = 0L        // ms * KB
    private var liveAfterGcKb = 0L
    private var integral = 0L         // area under "KB allocated since GC", in ms * KB
    private var lastSampleMs = 0L

    fun gcCompleted(nowMs: Long, liveKb: Long, gcCostMs: Long) {
        threshold = thresholdFactor * gcCostMs
        liveAfterGcKb = liveKb
        integral = 0
        lastSampleMs = nowMs
    }

    // TimeIntegral.AddSample(): area += elapsed ms * current value.
    fun shouldGc(nowMs: Long, heapKb: Long): Boolean {
        integral += (nowMs - lastSampleMs) * (heapKb - liveAfterGcKb)
        lastSampleMs = nowMs
        return integral >= threshold
    }

    fun thresholdMsKb() = threshold
}

data class Stats(val gcs: Int, val avgPeakGarbageMb: Double, val firstGcMs: Long?, val lastGcMs: Long?)

// Simulate `seconds` of app time in 1 ms steps. The app has a fixed live heap and
// allocates garbage at allocKbPerMs while `allocating(nowMs)` is true.
fun simulate(
    policy: String,
    seconds: Int,
    liveKb: Long,
    gcCostMs: Long,
    totalMemoryKb: Double,
    allocKbPerMs: Double,
    allocating: (Long) -> Boolean = { true },
): Stats {
    val util = UtilizationTrigger()
    val time = TimeBasedTrigger(totalMemoryKb)
    // Start right after a GC so both policies begin from the same state.
    util.gcCompleted(liveKb)
    time.gcCompleted(0, liveKb, gcCostMs)

    var garbage = 0.0
    var gcs = 0
    var peakSum = 0.0
    var firstGc: Long? = null
    var lastGc: Long? = null
    for (now in 1L..seconds * 1000L) {
        if (allocating(now)) garbage += allocKbPerMs
        val heapKb = liveKb + garbage.toLong()
        val trigger = if (policy == "util") util.shouldGc(heapKb) else time.shouldGc(now, heapKb)
        if (trigger) {
            gcs++
            peakSum += garbage
            if (firstGc == null) firstGc = now
            lastGc = now
            garbage = 0.0 // the model's GC frees all garbage instantly
            util.gcCompleted(liveKb)
            time.gcCompleted(now, liveKb, gcCostMs)
        }
    }
    val avgPeak = if (gcs == 0) 0.0 else peakSum / gcs / MB
    return Stats(gcs, avgPeak, firstGc, lastGc)
}

fun pct(x: Double) = "%.2f%%".format(x * 100)

fun main() {
    val deviceKb = 8.0 * 1024 * MB // 8 GiB device
    val liveKb = 100 * MB          // 100 MiB live heap
    val gcCostMs = 50L             // assumed CPU cost of one GC
    val seconds = 120

    val t = TimeBasedTrigger(deviceKb).apply { gcCompleted(0, liveKb, gcCostMs) }
    println("threshold = ${t.thresholdMsKb()} ms*KB (0.5 * $gcCostMs ms * 8 GiB)")
    println()
    println("Steady allocation, $seconds s, live heap 100 MiB, GC cost $gcCostMs ms")
    println("rate MiB/s | policy | GCs | GC every | GC CPU | peak garbage | garbage/device")
    for (rateMbPerS in listOf(1, 4, 16, 32)) {
        val kbPerMs = rateMbPerS * MB / 1000.0
        for (policy in listOf("util", "time")) {
            val s = simulate(policy, seconds, liveKb, gcCostMs, deviceKb, kbPerMs)
            val intervalMs = s.lastGcMs!! / s.gcs.toDouble()
            val cpu = gcCostMs / intervalMs
            val memFrac = s.avgPeakGarbageMb * MB / deviceKb
            println(
                "%10d | %-6s | %3d | %6.2f s | %6s | %8.1f MiB | %s".format(
                    rateMbPerS, policy, s.gcs, intervalMs / 1000, pct(cpu), s.avgPeakGarbageMb, pct(memFrac),
                ),
            )
        }
    }

    println()
    println("Burst then idle: 20 MiB/s for 1 s, then no allocation for 119 s")
    for (policy in listOf("util", "time")) {
        val s = simulate(policy, seconds, liveKb, gcCostMs, deviceKb, 20 * MB / 1000.0) { it <= 1000 }
        val first = s.firstGcMs?.let { "first GC at %.1f s".format(it / 1000.0) } ?: "no GC"
        println("%-4s: %d GC(s), %s".format(policy, s.gcs, first))
    }
}
```

`kotlinc GcModel.kt -Werror -include-runtime -d gcmodel.jar`로 컴파일하고 `java -jar gcmodel.jar`로 실행했다. 실제 출력은 다음과 같다.

```text
threshold = 209715200 ms*KB (0.5 * 50 ms * 8 GiB)

Steady allocation, 120 s, live heap 100 MiB, GC cost 50 ms
rate MiB/s | policy | GCs | GC every | GC CPU | peak garbage | garbage/device
         1 | util   |   3 |  32.00 s |  0.16% |     32.0 MiB | 0.39%
         1 | time   |   5 |  20.24 s |  0.25% |     20.2 MiB | 0.25%
         4 | util   |  15 |   8.00 s |  0.63% |     32.0 MiB | 0.39%
         4 | time   |  11 |  10.12 s |  0.49% |     40.5 MiB | 0.49%
        16 | util   |  59 |   2.00 s |  2.50% |     32.0 MiB | 0.39%
        16 | time   |  23 |   5.06 s |  0.99% |     81.0 MiB | 0.99%
        32 | util   | 120 |   1.00 s |  5.00% |     32.0 MiB | 0.39%
        32 | time   |  33 |   3.58 s |  1.40% |    114.5 MiB | 1.40%

Burst then idle: 20 MiB/s for 1 s, then no allocation for 119 s
util: 0 GC(s), no GC
time: 1 GC(s), first GC at 10.7 s
```

읽는 법:

- **Utilization**은 항상 32 MiB의 가비지를 허용한다. live 힙 100 MiB인 이 백그라운드 앱은 `heapmaxfree` 상한에 걸리기 때문이다. 그래서 GC CPU가 속도에 정비례해 0.16%에서 5%까지 늘어난다.
- **시간 기반**은 모든 행에서 "GC CPU"와 "garbage/device" 열이 같다. 이것이 균형 조건이다. 속도가 4배가 되면 간격은 2배만 줄고 가비지는 2배가 된다. 제곱근이 작동하는 모습이다. 숫자도 닫힌 식과 맞는다. 16 MiB/s에서 `sqrt(C · M / r)`은 5.06초다.
- **느리게 할당하는 앱은 더 자주 수집된다.** 1 MiB/s에서는 시간 기반 규칙이 예전 규칙보다 오히려 *더 많이* 일한다(0.25% 대 0.16%). 유휴 상태의 가비지 32 MiB는 들이는 비용보다 메모리 비용이 더 크기 때문이다. 블로그가 말한 재분배, 즉 메모리를 가장 많이 아낄 수 있는 곳으로 GC 노력을 옮기는 모습이다.
- **몰아서 할당한 뒤 유휴.** 힙이 target footprint 아래에 머물러 있으므로 예전 규칙은 한 번도 수집하지 않는다. 시간 기반 규칙은 10.7초에 수집한다. 20 MiB × 경과 시간이 임계값을 채우는 시점이다.

절대적인 숫자는 내가 가정한 50 ms GC 비용과 모델에서 뺀 부분에 따라 달라진다. 실제 기기에도 통하는 것은 그래프의 모양뿐이다.

## 트레이드오프와 한계

- **할당이 몰릴 때는 힙 크기가 더 나빠 보인다.** 의도된 동작이다. 바쁜 앱은 수집 횟수를 줄이려고 가비지를 더 오래 들고 있다. Dalvik "Heap Size"나 `totalMemory()`로 경보를 거는 대시보드는 Android 18에서 실제로는 없는 회귀를 보여 줄 것이다. `totalMemory() - freeMemory()`(`dumpsys meminfo`의 "Heap Alloc")나 공식 메모리 개요 문서의 지표를 쓰자.
- **할당 churn은 이제 CPU뿐 아니라 RAM도 잡아먹는다.** 예전 규칙에서는 churn을 줄이면 GC가 줄었다. 새 규칙에서는 힙도 작아진다. churn을 찾을 때 블로그가 권하는 도구는 Perfetto의 ART allocation profiling이다.
- **`System.gc()`는 상황을 더 나쁘게 만든다.** full·compacting 컬렉션을 강제하고 기기 전체의 균형을 우회한다.
- **네이티브 메모리도 계산되지만, 알림을 받을 때만이다.** 네이티브 진행도는 ART가 네이티브 할당을 통보받을 때(예: `NativeAllocationRegistry`를 통해)만 반영된다. 이제는 항상 full GC를 하는 대신 young GC를 고를 수도 있다.
- **확인하지 못한 것.** 출시된 Pixel 빌드나 Android 18 Beta의 플래그 상태는 모른다. 실제 앱에 미치는 영향도 확인하지 않았다. 블로그의 Pixel 결과는 Google 자체 측정이고, 여기서는 그대로 인용만 했다.

## 정리

1. ART의 새 트리거는 **GC CPU 비율 = 기기 RAM 중 가비지 비율**이 되는 시점에 수집한다. 소스에서는 힙 증가 곡선 아래 면적에 대한 임계값 `0.5 × 측정된 GC CPU ms × 기기 RAM`으로 구현된다.
2. 결과는 **제곱근 규칙**이다. 한 사이클의 가비지가 √(할당 속도)에 비례하므로, 빠르게 할당하는 앱은 여유를 얻고 느리거나 유휴인 앱은 수집된다.
3. 남은 튜닝은 `heapsize`, `heapgrowthlimit`, 그리고 cost factor 하나(기본값 `1.0`)뿐이다. 나머지는 측정된 GC 비용과 전체 RAM에 맞춰 자동으로 조정된다.
4. Android 18에서는 모든 앱에 켜질 예정이다. churn을 줄이고, `System.gc()` 호출을 지우고, `totalMemory()`나 `freeMemory()`로 GC를 예측하지 말자.

## References

- Android Developers Blog, "How it works: time-based garbage collection triggering" (December 17, 2026): https://developer.android.com/blog/posts/time-based-garbage-collection-triggering
- AOSP ART, `time_based_gc_trigger.cc` (android17-qpr2-release, commit 17abc0e): https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/gc/time_based_gc_trigger.cc
- AOSP ART, `time_based_gc_trigger.h`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/gc/time_based_gc_trigger.h
- AOSP ART, `heap.cc`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/gc/heap.cc
- AOSP ART, `runtime.cc`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/runtime/runtime.cc
- AOSP ART, `art-rw-flags.aconfig`: https://android.googlesource.com/platform/art/+/17abc0efe3aaf5bf18abc9de2c3c9d01f7af84d2/build/flags/art-rw-flags.aconfig
- AOSP frameworks/base, `AndroidRuntime.cpp` (android17-qpr2-release): https://android.googlesource.com/platform/frameworks/base/+/008444ab4b0b846a884dcbe6de97d8d5cd4e7451/core/jni/AndroidRuntime.cpp
- AOSP ART, `gc_configuration.md` (android-17.0.0_r1): https://android.googlesource.com/platform/art/+/refs/tags/android-17.0.0_r1/runtime/gc_configuration.md
- AOSP ART, `native_gc_triggering.md` (android-17.0.0_r1): https://android.googlesource.com/platform/art/+/refs/tags/android-17.0.0_r1/runtime/native_gc_triggering.md
- Kirisame, Shenoy, Panchekha, "Optimal Heap Limits for Reducing Browser Memory Use", OOPSLA 2022: https://arxiv.org/abs/2204.10455 (DOI https://doi.org/10.1145/3563323)
- Perfetto, ART allocation profiling: https://perfetto.dev/docs/data-sources/native-heap-profiler#art-allocation-profiling
