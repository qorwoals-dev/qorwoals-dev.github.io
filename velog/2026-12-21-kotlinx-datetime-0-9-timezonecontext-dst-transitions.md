---
title: "kotlinx-datetime 0.9: TimeZoneContext, 앱에 내장하는 tzdata, 명시적인 DST 처리"
tags: [android, kotlin, kotlinx-datetime, timezones]
english_post: /blog/kotlinx-datetime-0-9-timezonecontext-dst-transitions/
---

2026년 12월 18일, `kotlinx-datetime` 0.9.0이 Maven Central에 올라왔다. 이 라이브러리의 릴리스는 보통 작은 추가 기능 목록으로 끝나지만 이번에는 다르다. 변경 로그에 "Timezone rework"와 "Transition handling rework"라는 섹션이 따로 있고, 둘 다 대부분의 앱에 이미 있는 코드를 건드린다.

- `TimeZone.of(id)`와 `TimeZone.currentSystemDefault()`가 deprecated되었다. 대체 API인 `TimeZoneContext`는 전역으로 호출하기보다 주입해서 쓰도록 설계되었다.
- 새 아티팩트 `kotlinx-datetime-zoneinfo`가 IANA 타임존 데이터베이스 사본을 직접 담아 배포한다. 0.9.0 이전에는 Wasm/WASI용으로만 배포되었지만, 이제 안드로이드 앱이 쓰는 JVM 아티팩트를 포함해 모든 타깃용으로 나온다.
- `LocalDateTime.toInstant(timeZone)`이 deprecated되었다. 이제는 서머타임(DST) 전환 때문에 현지 시각이 건너뛰어지거나 두 번 나타날 때 어떻게 처리할지 직접 정해야 한다.
- `TimeZone.toString()`이 더 이상 타임존 id를 반환하지 않는다. 동작이 바뀌었는데도 컴파일러는 경고하지 않는다.

이 글에서는 안드로이드 리마인더 스케줄러를 예제로 삼아 네 가지를 JVM에서 직접 확인한다. 그리고 실제 tz 데이터로, 내장 데이터베이스가 지금 안드로이드 기기에서 왜 중요한지도 보여 준다.

## 버전과 실행 환경

| 항목 | 버전 |
|---|---|
| kotlinx-datetime | **0.9.0** (**0.8.0**과 비교) |
| kotlinx-datetime-zoneinfo | **2026f-spi.0.9.0** (IANA tzdata 2026f) |
| Kotlin | Kotlin Gradle plugin 2.5.0 |
| 빌드 / JDK | Gradle 8.14.3, OpenJDK 21.0.13 (JDK 자체 tzdata도 2026f) |

모든 실행은 데스크톱 JVM에서 했다. 안드로이드 앱도 같은 JVM 아티팩트를 쓴다(라이브러리가 안드로이드 전용 변형을 따로 배포하지 않는다). 다만 기기나 에뮬레이터에서는 돌려 보지 않았다. JVM 구현이 `java.time` 위에 만들어져 있기 때문에, README에는 여전히 API 26 미만에서는 core library desugaring이 필요하다고 적혀 있다.

## 배경: 기존 API의 두 가지 문제

기존 API에는 약점이 두 군데 있었다.

**타임존 규칙을 어디서 가져오는가.** `TimeZone.of("Europe/Berlin")`은 항상 플랫폼에 물었다. JVM에서는 `java.time.ZoneId.of(id)`이다. 안드로이드에서 플랫폼 데이터는 기기 안에 있다. 안드로이드 문서에 따르면 `java.util.TimeZone` 같은 `libcore` 클래스는 기기의 `tzdata` 파일을 읽는다. 안드로이드 10부터 이 파일은 전체 시스템 업데이트가 아니라 메인라인 모듈(APEX)로 업데이트된다. 같은 페이지에는 이런 문장도 있다. "Android stopped providing Android 10 time zone patches in August 2026 and TZDB 2026c was the last patch." 즉 제조사가 따로 업데이트를 내주지 않는 한, 지금 안드로이드 10 폰에는 2026c가 들어 있을 수 있다.

2026c가 정말 "오래된" 데이터일까? IANA는 그 뒤로 세 번 릴리스를 냈고, 셋 다 북미의 미래 시각을 바꾼다.

- **2026d**: 캐나다 노스웨스트 준주(`America/Inuvik`)가 1년 내내 -06을 유지한다.
- **2026e**: 매니토바(`America/Winnipeg`)가 2026년 11월 1일 이후 -05로 고정된다.
- **2026f**: 쿠바(`America/Havana`)가 2026년 11월 1일에 시간을 되돌리지 않고 2027년 11월 7일까지 -04를 유지한다.

2026c와 2026f 소스를 `zic`으로 컴파일하고, 2026년 11월에 무슨 일이 일어나는지 `zdump`로 확인했다.

```bash
for v in 2026c 2026f; do
  mkdir -p $v && curl -s https://data.iana.org/time-zones/releases/tzdata$v.tar.gz | tar xz -C $v
  zic -d $v/out $v/northamerica
  echo "# tzdata $v"
  # zdump needs absolute paths, or it falls back to the system zoneinfo
  zdump -v -c 2026,2027 "$PWD/$v/out/America/Winnipeg" "$PWD/$v/out/America/Havana" |
    grep Nov | sed "s#$PWD/$v/out/##"
done
```

```text
# tzdata 2026c
America/Winnipeg  Sun Nov  1 06:59:59 2026 UT = Sun Nov  1 01:59:59 2026 CDT isdst=1 gmtoff=-18000
America/Winnipeg  Sun Nov  1 07:00:00 2026 UT = Sun Nov  1 01:00:00 2026 CST isdst=0 gmtoff=-21600
America/Havana    Sun Nov  1 04:59:59 2026 UT = Sun Nov  1 00:59:59 2026 CDT isdst=1 gmtoff=-14400
America/Havana    Sun Nov  1 05:00:00 2026 UT = Sun Nov  1 00:00:00 2026 CST isdst=0 gmtoff=-18000
# tzdata 2026f
America/Winnipeg  Sun Nov  1 06:59:59 2026 UT = Sun Nov  1 01:59:59 2026 CDT isdst=1 gmtoff=-18000
America/Winnipeg  Sun Nov  1 07:00:00 2026 UT = Sun Nov  1 02:00:00 2026 EST isdst=0 gmtoff=-18000
```

2026c에서는 두 도시 모두 11월 1일에 시간을 되돌리고 겨울 내내 한 시간 늦은 상태로 남는다. 2026f에서는 위니펙이 같은 오프셋 그대로 EST로 바뀌기만 하고, 아바나는 2026년 11월에 전환이 아예 없다. 그래서 오늘, 2026년 12월 21일 기준으로 2026c를 가진 기기는 위니펙과 아바나의 현지 시각을 실제 시계보다 한 시간 늦게 보여 준다.

**DST 전환일에 현지 시각이 무엇을 뜻하는가.** 시계가 02:00에서 03:00으로 건너뛰는 날에는 02:30 리마인더에 대응하는 순간이 없다. 시계가 되돌아가는 날에는 01:30 리마인더에 대응하는 순간이 두 개다. 0.8.0의 `LocalDateTime.toInstant(zone)`은 조용히 하나를 골랐다. 대부분의 코드는 그게 무엇인지 따져 본 적이 없다.

## TimeZoneContext: 규칙의 출처를 주입하기

0.9.0은 예전 companion 함수들을 세 개의 인터페이스로 나눈다.

- `TimeZoneDatabase`: `get(id)`, `getOrNull(id)`, `availableZoneIds()`. 규칙을 어디서 가져오는지를 담당한다.
- `TimeZoneIdProvider`: `currentTimeZoneId()`. 사용자가 어느 타임존에 있는지를 알려 준다.
- `TimeZoneContext`: 위 둘에 `currentTimeZone()`을 더한 것이다.

구현체는 두 가지다. `TimeZoneContext.System`은 deprecated된 함수들과 똑같이 동작한다. JVM에서 `get`은 `ZoneId.of`를 감싸고, `currentTimeZoneId()`는 `java.util.TimeZone.getDefault().id`를 돌려준다. `kotlinx-datetime-zoneinfo`에 들어 있는 `TimeZoneContext.Bundled`는 아티팩트 안에 담긴 타임존 파일을 읽는다. 다만 현재 타임존의 *id*는 여전히 시스템에서 가져온다. KDoc은 이를 "시스템 타임존 데이터베이스가 오래되었을 가능성이 있을 때 `TimeZoneContext.System`을 그대로 대체할 수 있는 구현"이라고 설명한다.

deprecation에는 `ReplaceWith`가 붙어 있어서, IDE가 `TimeZone.of(id)`를 `TimeZoneContext.System.get(id)`로 바꿔 줄 수 있다. 하지만 변경 로그는 거기서 멈추지 말라고 한다. 권장 마이그레이션 경로는 일괄 치환이 아니라 "의존성 주입으로 `TimeZoneContext`를 전달하는 것"이다. `System`의 KDoc은 라이브러리 코드라면 이것이 "엄격한 요구 사항"이라고까지 덧붙인다.

opt-in에 관해 두 가지만 짚자. `TimeZoneDatabase`나 `TimeZoneContext`를 직접 구현하려면 `ExperimentalForInheritanceTimeZoneApi`에 opt-in해야 한다. `TimeZoneIdProvider`에는 그런 표시가 없다. 그래서 테스트에서 "사용자가 뉴욕에 있다"는 상황을 opt-in 없이 평범한 object 하나로 흉내 낼 수 있다. 아래 코드가 그렇게 한다.

KDoc에 있는 캐싱 관련 주의 사항도 있다. `TimeZoneContext.System`은 타임존 데이터를 "영원히" 캐시하므로, tzdata 업데이트는 앱을 재시작해야 반영된다. `currentTimeZone()`도 변경을 따라가지 않는다. 사용자가 기기의 타임존을 바꾸면 다시 물어봐야 한다.

## TransitionHandler: DST 공백이 무슨 뜻인지 정하기

이제 `LocalDateTime`을 `Instant`로 바꾸는 모든 변환이 `TransitionHandler`를 받는다. 0.9.0에는 내장 핸들러가 네 개 있다.

| 핸들러 | 공백(gap, 02:30이 존재하지 않음) | 중복(overlap, 01:30이 두 번 있음) |
|---|---|---|
| `USE_OFFSET_BEFORE` | 이전 오프셋을 써서 02:30이 03:30이 된다 | 첫 번째. 단, 선호 오프셋이 주어지면 두 번째를 고를 수 있다 |
| `FIND_EARLIEST_VALID_TIME` | 전환 순간(03:00) | 항상 첫 번째 |
| `REQUIRE_RESOLVED` | 예외 | 오프셋을 넘기지 않으면 예외 |
| `REJECT_TRANSITIONS` | 예외 | 예외 |

KDoc에 따르면 `USE_OFFSET_BEFORE`는 "`java.time`의 기본 전환 처리와 같고", `Instant.plus(DateTimePeriod, zone)`나 `until` 같은 달력 연산의 기본값이다. 이런 함수들은 그대로 동작하고, 선택적인 `onTransition` 파라미터가 생겼을 뿐이다. 기본값을 잃은 것은 `toInstant`뿐이다.

`toInstant`는 선택적인 `utcOffset`도 받는다. 평범한 시각이면 이 오프셋을 검사해서 맞지 않을 때 예외를 던진다. 전환 구간의 시각이면 이 오프셋이 핸들러에 `preferredOffset`으로 전달된다. 현지 시각과 함께 오프셋도 저장해 두었다면, 이걸로 "두 번째 01:30"을 지정할 수 있다.

내장 핸들러 네 개는 안정 API다. 인터페이스 메서드는 그렇지 않다. 핸들러를 직접 만들려면 `ExperimentalTransitionHandlerApi`에 opt-in해야 하고, 이 애너테이션의 메시지는 "The name `TransitionHandler` and the built-in implementations are stable."이라고 적고 있다.

이와 함께 0.9.0에 새로 생긴 API로는 `Regular`, `Gap`, `Overlap` 중 하나를 돌려주는 `TimeZone.offsetInfoFor(dateTime)`, 그리고 `standardOffsetAt`, `transitionsAfter`, `transitionsBefore`가 있다.

## 예제: 매일 울리는 리마인더

리마인더는 사용자가 입력한 그대로, 벽시계 시각과 타임존 id로 저장한다. 스케줄러는 필요한 출처를 주입받는다.

```kotlin
package demo

import kotlin.time.Clock
import kotlin.time.Instant
import kotlinx.datetime.*

/** A daily reminder as the user entered it: a wall-clock time in a named zone. */
data class Reminder(val time: LocalTime, val zoneId: String)

class ReminderScheduler(
    private val zones: TimeZoneDatabase,      // where rules come from
    private val currentZone: TimeZoneIdProvider, // which zone the user is in
    private val clock: Clock,
) {
    fun create(time: LocalTime): Reminder =
        // Store the id, never toString(): in 0.9.0 toString() is a debug string.
        Reminder(time, currentZone.currentTimeZoneId())

    /** The instant to hand to AlarmManager for [reminder] on [date]. */
    fun triggerOn(date: LocalDate, reminder: Reminder): Instant {
        val zone = zones.get(reminder.zoneId)
        // 02:30 on a spring-forward day does not exist; fire at the
        // first valid moment (03:00) rather than an hour late (03:30).
        return date.atTime(reminder.time)
            .toInstant(zone, TransitionHandler.FIND_EARLIEST_VALID_TIME)
    }

    fun today(reminder: Reminder): LocalDate =
        clock.todayIn(zones.get(reminder.zoneId))
}
```

리마인더에는 `FIND_EARLIEST_VALID_TIME`이 잘 맞는다. 서머타임이 시작되는 날, 사용자는 02:30 리마인더를 03:30보다 03:00에 받는 편을 원할 것이다. 서머타임이 끝나는 날에는 한 시간 뒤가 아니라 첫 번째 01:30에 울린다.

빌드 파일과 실행 프로그램은 다음과 같다.

```kotlin
plugins {
    kotlin("jvm") version "2.5.0"
    application
}

dependencies {
    implementation("org.jetbrains.kotlinx:kotlinx-datetime:0.9.0")
    // Optional: tzdata 2026f bundled with the app instead of the device's copy.
    implementation("org.jetbrains.kotlinx:kotlinx-datetime-zoneinfo:2026f-spi.0.9.0")
}

kotlin { jvmToolchain(21) }
application { mainClass.set("demo.MainKt") }
```

```kotlin
package demo

import kotlin.time.Clock
import kotlin.time.Instant
import kotlinx.datetime.*
import kotlinx.datetime.zoneinfo.Bundled

val handlers = listOf(
    "USE_OFFSET_BEFORE" to TransitionHandler.USE_OFFSET_BEFORE,
    "FIND_EARLIEST_VALID_TIME" to TransitionHandler.FIND_EARLIEST_VALID_TIME,
    "REQUIRE_RESOLVED" to TransitionHandler.REQUIRE_RESOLVED,
    "REJECT_TRANSITIONS" to TransitionHandler.REJECT_TRANSITIONS,
)

fun resolveAll(dateTime: LocalDateTime, zone: TimeZone, utcOffset: UtcOffset? = null) {
    println("$dateTime: ${zone.offsetInfoFor(dateTime)}")
    for ((name, handler) in handlers) {
        val text = runCatching { dateTime.toInstant(zone, handler, utcOffset) }.fold(
            onSuccess = { "$it" },
            onFailure = { "${it::class.simpleName}" },
        )
        println("  %-24s %s".format(name, text))
    }
}

fun main() {
    val ny = TimeZoneContext.System.get("America/New_York")

    println("== toString() vs id ==")
    println("id:       ${ny.id}")
    println("toString: $ny")
    println("bundled:  ${TimeZoneContext.Bundled.get("America/New_York")}")
    println("get(toString()): ${TimeZoneContext.System.getOrNull(ny.toString())}")

    println("\n== Offsets on 2026-12-21 ==")
    val noon = Instant.parse("2026-12-21T12:00:00Z")
    for (id in listOf("America/Winnipeg", "America/Havana")) {
        val system = TimeZoneContext.System.get(id).offsetAt(noon)
        val bundled = TimeZoneContext.Bundled.get(id).offsetAt(noon)
        println("$id: System=$system Bundled=$bundled")
    }

    println("\n== Spring forward (gap) in America/New_York ==")
    resolveAll(LocalDateTime(2027, 3, 14, 2, 30), ny)

    println("\n== Fall back (overlap) in America/New_York ==")
    resolveAll(LocalDateTime(2027, 11, 7, 1, 30), ny)
    println("-- same, with utcOffset = -05:00 --")
    resolveAll(LocalDateTime(2027, 11, 7, 1, 30), ny, UtcOffset(hours = -5))

    println("\n== ReminderScheduler with injected sources ==")
    val fixedClock = object : Clock {
        override fun now() = Instant.parse("2027-03-14T05:00:00Z")
    }
    val userInNewYork = object : TimeZoneIdProvider {
        override fun currentTimeZoneId() = "America/New_York"
    }
    val scheduler = ReminderScheduler(TimeZoneContext.Bundled, userInNewYork, fixedClock)
    val reminder = scheduler.create(LocalTime(2, 30))
    val today = scheduler.today(reminder)
    println("$reminder, today=$today")
    println("trigger today:    ${scheduler.triggerOn(today, reminder)}")
    println("trigger tomorrow: ${scheduler.triggerOn(today.plus(1, DateTimeUnit.DAY), reminder)}")

    println("\n== Context parameters ==")
    context(ny) {
        val instant = LocalDateTime(2027, 3, 14, 2, 30)
            .toInstant(TransitionHandler.FIND_EARLIEST_VALID_TIME)
        println("$instant -> ${instant.toLocalDateTime()}")
    }
}
```

`settings.gradle.kts`에는 `mavenCentral()`과 `gradlePluginPortal()`만 선언했다. `gradle run`의 출력:

```text
== toString() vs id ==
id:       America/New_York
toString: America/New_York[JVM, version 2026f]
bundled:  America/New_York[TimeZoneContext.Bundled]
get(toString()): null

== Offsets on 2026-12-21 ==
America/Winnipeg: System=-05:00 Bundled=-05:00
America/Havana: System=-04:00 Bundled=-04:00

== Spring forward (gap) in America/New_York ==
2027-03-14T02:30: Gap(2027-03-14T07:00:00Z, offsetBefore=-05:00, offsetAfter=-04:00)
  USE_OFFSET_BEFORE        2027-03-14T07:30:00Z
  FIND_EARLIEST_VALID_TIME 2027-03-14T07:00:00Z
  REQUIRE_RESOLVED         IllegalArgumentException
  REJECT_TRANSITIONS       IllegalArgumentException

== Fall back (overlap) in America/New_York ==
2027-11-07T01:30: Overlap(2027-11-07T06:00:00Z, offsetBefore=-04:00, offsetAfter=-05:00)
  USE_OFFSET_BEFORE        2027-11-07T05:30:00Z
  FIND_EARLIEST_VALID_TIME 2027-11-07T05:30:00Z
  REQUIRE_RESOLVED         IllegalArgumentException
  REJECT_TRANSITIONS       IllegalArgumentException
-- same, with utcOffset = -05:00 --
2027-11-07T01:30: Overlap(2027-11-07T06:00:00Z, offsetBefore=-04:00, offsetAfter=-05:00)
  USE_OFFSET_BEFORE        2027-11-07T06:30:00Z
  FIND_EARLIEST_VALID_TIME 2027-11-07T05:30:00Z
  REQUIRE_RESOLVED         2027-11-07T06:30:00Z
  REJECT_TRANSITIONS       IllegalArgumentException

== ReminderScheduler with injected sources ==
Reminder(time=02:30, zoneId=America/New_York), today=2027-03-14
trigger today:    2027-03-14T07:00:00Z
trigger tomorrow: 2027-03-15T06:30:00Z

== Context parameters ==
2027-03-14T07:00:00Z -> 2027-03-14T03:00
```

부분별로 살펴보자.

**`toString()`은 이제 디버그용 문자열이다.** 시스템 타임존은 `America/New_York[JVM, version 2026f]`, 내장 타임존은 `America/New_York[TimeZoneContext.Bundled]`이다. KDoc에는 "프로그램이 이전 동작에 의존했다면 `toString` 호출을 `id`로 바꾸라"고 적혀 있다. `zone.toString()`을 Room 컬럼, DataStore, URL, 분석 이벤트에 써 넣은 적이 있다면, 0.9.0에서는 거기에 다른 값이 들어간다. 그리고 그 값을 `get`으로 다시 읽으면 실패한다(위에서 `getOrNull`이 `null`을 반환했다). 문자열 템플릿도 찾아봐야 한다. `"$zone"`도 `toString()`을 호출한다.

**여기서는 System과 Bundled가 일치한다. 이 JDK도 2026f를 갖고 있기 때문이다.** 2026c에 머문 기기라면, 위 `zdump` 출력에서 보듯 위니펙과 아바나의 `System` 값이 각각 -06:00과 -05:00으로 나올 것이다. 실제 기기에서 확인하지는 않았다. 두 타임존 객체는 서로 `equal`하지도 않다. 간단히 확인해 보니 `System.get("America/New_York") == Bundled.get("America/New_York")`가 `false`였다. KDoc도 이를 허용한다. 서로 다른 데이터베이스에서 온 타임존은 "같을 *수도* 있지만 보장되지는 않는다." 한 비교 안에서 출처를 섞지 말자.

**공백과 중복.** 2027년 3월 14일 뉴욕에서 02:30은 `Gap`이다. `USE_OFFSET_BEFORE`는 07:30Z, 즉 03:30 EDT를 준다. `FIND_EARLIEST_VALID_TIME`은 07:00Z, 즉 03:00 EDT를 준다. 2027년 11월 7일의 01:30은 `Overlap`이다. 관대한 두 핸들러는 모두 첫 번째 01:30(EDT)인 05:30Z를 고른다. `utcOffset = -05:00`을 넘기면 `USE_OFFSET_BEFORE`와 `REQUIRE_RESOLVED`는 두 번째인 06:30Z를 고른다. `FIND_EARLIEST_VALID_TIME`은 KDoc에 적힌 대로 오프셋을 무시한다.

**컨텍스트 파라미터.** 0.9.0은 타임존에 의존하는 함수들의 컨텍스트 파라미터 버전을 추가했으므로 `context(zone) { ... }`이 동작한다. KGP 2.5.0에서는 별도의 컴파일러 플래그 없이 컴파일되었다.

## 경고만 억제하면 달라지는 게 있을까?

없다. 그래서 마이그레이션을 단계적으로 진행해도 안전하다. 예전 방식의 코드를 두 버전으로 각각 컴파일해 봤다.

```kotlin
package demo

import kotlinx.datetime.*
import kotlin.time.Instant

fun main() {
    val zone = TimeZone.of("America/New_York")
    println("toString: $zone")
    println("gap:      ${LocalDateTime(2027, 3, 14, 2, 30).toInstant(zone)}")
    println("overlap:  ${LocalDateTime(2027, 11, 7, 1, 30).toInstant(zone)}")
    with(zone) {
        println("with:     ${Instant.parse("2027-03-14T07:00:00Z").toLocalDateTime()} ${LocalDateTime(2027, 3, 14, 2, 30).toInstant()}")
    }
}
```

0.8.0의 결과:

```text
toString: America/New_York
gap:      2027-03-14T07:30:00Z
overlap:  2027-11-07T05:30:00Z
with:     2027-03-14T03:00 2027-03-14T07:30:00Z
```

0.9.0에서도 코드는 그대로 컴파일된다. deprecation 경고는 네 개 나온다(여기서는 파일 경로를 뺐다).

```text
'fun of(zoneId: String): TimeZone' is deprecated. Use TimeZoneContext.System.get instead.
'fun LocalDateTime.toInstant(timeZone: TimeZone, youShallNotPass: OverloadMarker = ...): Instant' is deprecated. Explicitly pass a TransitionHandler to `toInstant` calls.
'fun LocalDateTime.toInstant(timeZone: TimeZone, youShallNotPass: OverloadMarker = ...): Instant' is deprecated. Explicitly pass a TransitionHandler to `toInstant` calls.
'context(timeZone: TimeZone) fun LocalDateTime.toInstant(): Instant' is deprecated. Explicitly pass a TransitionHandler to `toInstant` calls.
toString: America/New_York[JVM, version 2026f]
gap:      2027-03-14T07:30:00Z
overlap:  2027-11-07T05:30:00Z
with:     2027-03-14T03:00 2027-03-14T07:30:00Z
```

Instant 값은 똑같다. deprecated된 `toInstant(zone)`은 `toInstant(zone, TransitionHandler.USE_OFFSET_BEFORE)`로 구현되어 있고, `ReplaceWith`도 바로 그 코드다. 출력에서 바뀐 것은 `toString`뿐인데, 여기에는 경고가 없었다. 예전의 `with(zone) { ... }` 스타일도 여전히 컴파일된다. 예전에 호출하던 멤버 함수는 이제 `HIDDEN`이 되었고, 그 자리를 컨텍스트 파라미터 함수가 대신하기 때문이다.

## 트레이드오프와 한계

- **크기.** README는 `kotlinx-datetime-zoneinfo`가 "작성 시점 기준 1메가바이트를 차지한다"고 하며, 오래된 데이터의 위험과 저울질해 보라고 권한다. 내가 받은 JVM jar는 압축 상태로 275,981바이트, 압축을 풀면 384,226바이트였고 `tzdb/` 항목이 618개였다. APK에 실제로 얼마나 더해지는지는 측정하지 않았다.
- **업데이트 책임이 앱으로 넘어온다.** 내장 데이터는 배포한 아티팩트 버전만큼만 최신이다. 버전 문자열(`2026f-spi.0.9.0`)은 tzdata 릴리스를 맨 앞에 두고, README는 이 아티팩트가 "IANA 공식 발표 직후 곧 업데이트된다"고 한다. 그래도 반영하려면 의존성을 올리고 앱을 다시 배포해야 한다. 최신 상태의 안드로이드 기기라면 시스템 사본이 앱에 넣은 것보다 더 새로울 수도 있다.
- **안드로이드에서는 테스트하지 않았다.** JVM에서 `Bundled`는 `ClassLoader.getResourceAsStream("tzdb/<id>")`로 타임존을 읽는다. 안드로이드는 의존성의 Java 리소스를 APK에 포함하지만, 실제 기기나 R8, 리소스 축소(resource shrinking) 환경에서는 확인하지 않았다.
- **현재 타임존 id는 여전히 기기에서 온다.** 시스템의 id를 내장 데이터가 모르면 `Bundled.currentTimeZone()`은 `IllegalTimeZoneException`을 던진다.
- **실험적인 부분.** 커스텀 데이터베이스와 커스텀 핸들러는 opt-in이 필요하고, "크게 바뀔 수 있다".
- **변경 로그의 다른 호환성 변경**(테스트하지 않음): deprecation 단계를 올리면서 0.6.x 이하와의 바이너리 호환성이 깨졌다(#671). 시스템 데이터베이스는 이제 미리 정해진 id 집합에 대해서만 `FixedOffsetTimeZone`을 반환한다(#680). `TimeSource.asClock`은 `kotlin.time`의 함수로 대체되었다(#558). API에는 unused return value checker용 표시도 붙었다(#661).

## 정리

- 타임존 이름을 저장하거나 비교하는 곳에서는 `zone.toString()`을 모두 `zone.id`로 바꾸자. 0.9.0에서 컴파일러 경고 없이 출력이 바뀌는 변경은 이것뿐이다.
- 곳곳에서 `TimeZoneContext.System`을 부르는 대신 `TimeZoneDatabase`, `TimeZoneIdProvider`, `TimeZoneContext`를 주입하자. 테스트에서 `TimeZoneIdProvider`를 가짜로 만드는 데는 opt-in이 필요 없다.
- `toInstant`를 호출할 때마다 `TransitionHandler`를 의도적으로 고르자. `USE_OFFSET_BEFORE`는 예전 동작을 그대로 유지한다. `FIND_EARLIEST_VALID_TIME`은 알람과 리마인더에 맞다. `REQUIRE_RESOLVED`는 정확해야 하는 사용자 입력에 맞다.
- 사용자가 더 이상 tz 업데이트를 받지 못하는 기기(안드로이드 10의 마지막 패치는 2026c)를 쓰고, 그 이후 규칙이 바뀐 타임존을 다룬다면 `TimeZoneContext.Bundled`를 고려하자. 다만 크기 부담과 그에 묶이는 배포 주기를 함께 따져 봐야 한다.

## 참고 자료

- kotlinx-datetime CHANGELOG (0.9.0 섹션): https://github.com/Kotlin/kotlinx-datetime/blob/master/CHANGELOG.md
- kotlinx-datetime README (`kotlinx-datetime-zoneinfo`, 안드로이드 desugaring 안내): https://github.com/Kotlin/kotlinx-datetime/blob/master/README.md
- "Version 0.9.0" 커밋 시점의 kotlinx-datetime 소스 (`TimeZone.kt`, `TimeZoneContext.kt`, `TransitionHandler.kt`, `Annotations.kt`, `TimeZoneJvm.kt`, `BundledTimeZoneContext.kt`): https://github.com/Kotlin/kotlinx-datetime/tree/452b64d6f917daf19781031da7e6108fc618e237
- Maven Central의 `kotlinx-datetime-jvm` 0.9.0: https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-datetime-jvm/0.9.0/
- Maven Central의 `kotlinx-datetime-zoneinfo-jvm` 2026f-spi.0.9.0: https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-datetime-zoneinfo-jvm/2026f-spi.0.9.0/
- IANA tz 데이터베이스 NEWS (2026c~2026f): https://data.iana.org/time-zones/tzdb/NEWS
- IANA tzdata 릴리스: https://data.iana.org/time-zones/releases/
- Android Open Source Project, Time zone rules: https://source.android.com/docs/core/permissions/timezone-rules
- Android Open Source Project, Time zone module: https://source.android.com/docs/core/ota/modular-system/timezone
- Kotlin 문서, unused return value checker: https://kotlinlang.org/docs/unused-return-value-checker.html
