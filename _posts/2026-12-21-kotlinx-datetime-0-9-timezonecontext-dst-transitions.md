---
title: "kotlinx-datetime 0.9: TimeZoneContext, bundled tzdata, and explicit DST handling"
tags: [android, kotlin, kotlinx-datetime, timezones]
---

`kotlinx-datetime` 0.9.0 was published to Maven Central on December 18, 2026. Most releases of this library are a list of small additions. This one is different. Its changelog has a section called "Timezone rework" and another called "Transition handling rework", and both change code that most apps already have:

- `TimeZone.of(id)` and `TimeZone.currentSystemDefault()` are deprecated. Their replacement, `TimeZoneContext`, is meant to be injected rather than called globally.
- A new artifact, `kotlinx-datetime-zoneinfo`, ships its own copy of the IANA time zone database. Before 0.9.0 it was published only for Wasm/WASI; now it exists for every target, including the JVM artifact that Android apps use.
- `LocalDateTime.toInstant(timeZone)` is deprecated. You now have to say what should happen when the local time is skipped or repeated by a daylight saving time (DST) change.
- `TimeZone.toString()` no longer returns the zone id. This is a behavior change that the compiler will not warn you about.

This post goes through all four on the JVM, with an Android reminder scheduler as the running example. It also shows, with real tz data, why the bundled database matters for Android devices right now.

## Versions and setup

| Item | Version |
|---|---|
| kotlinx-datetime | **0.9.0** (compared with **0.8.0**) |
| kotlinx-datetime-zoneinfo | **2026f-spi.0.9.0** (IANA tzdata 2026f) |
| Kotlin | Kotlin Gradle plugin 2.5.0 |
| Build / JDK | Gradle 8.14.3, OpenJDK 21.0.13 (its own tzdata is also 2026f) |

Everything ran on the desktop JVM. Android apps get the same JVM artifact (the library publishes no separate Android variant), but I did not run this on a device or emulator. The README still says that below API 26 you need core library desugaring, because the JVM implementation is built on `java.time`.

## Background: two problems with the old API

The old API had two weak spots.

**Where time zone rules come from.** `TimeZone.of("Europe/Berlin")` always asked the platform. On the JVM that means `java.time.ZoneId.of(id)`. On Android, the platform data lives on the device. Android's own documentation says that `libcore` classes such as `java.util.TimeZone` read the device's `tzdata` file. Since Android 10, that file is updated through a mainline module (an APEX) rather than a full system update. The same page also says: "Android stopped providing Android 10 time zone patches in August 2026 and TZDB 2026c was the last patch." So an Android 10 phone today may have 2026c, unless its manufacturer ships updates itself.

Is 2026c "old"? IANA has published three releases since then, and each one changes future times in North America:

- **2026d**: Canada's Northwest Territories (`America/Inuvik`) stays on -06 all year.
- **2026e**: Manitoba (`America/Winnipeg`) moves to permanent -05 after November 1, 2026.
- **2026f**: Cuba (`America/Havana`) does not fall back on November 1, 2026 and stays on -04 until November 7, 2027.

I compiled the 2026c and 2026f sources with `zic` and asked `zdump` what happens in November 2026:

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

With 2026c, both cities fall back on November 1 and stay an hour behind for the whole winter. With 2026f, Winnipeg switches to EST at the same offset, and Havana has no November 2026 transition at all. So today, December 21, 2026, a device on 2026c shows local time in Winnipeg and Havana one hour behind the real clocks.

**What a local time means on DST days.** A reminder at 02:30 has no matching instant on the day clocks jump from 02:00 to 03:00. A reminder at 01:30 has two matching instants on the day clocks go back. `LocalDateTime.toInstant(zone)` in 0.8.0 silently picked an answer. Most code never asked what that answer was.

## TimeZoneContext: injecting where rules come from

0.9.0 splits the old companion functions into three interfaces:

- `TimeZoneDatabase`: `get(id)`, `getOrNull(id)`, `availableZoneIds()`. This is where the rules come from.
- `TimeZoneIdProvider`: `currentTimeZoneId()`. This says which zone the user is in.
- `TimeZoneContext`: both of the above, plus `currentTimeZone()`.

There are two implementations. `TimeZoneContext.System` behaves like the deprecated functions: on the JVM, `get` wraps `ZoneId.of`, and `currentTimeZoneId()` returns `java.util.TimeZone.getDefault().id`. `TimeZoneContext.Bundled`, from `kotlinx-datetime-zoneinfo`, reads the zone files packed inside the artifact, while still taking the current zone *id* from the system. Its KDoc calls it "a drop-in replacement for `TimeZoneContext.System` for cases where the system timezone database is likely outdated."

The deprecations have `ReplaceWith`, so the IDE can rewrite `TimeZone.of(id)` to `TimeZoneContext.System.get(id)`. The changelog asks you not to stop there: "The recommended migration path is not to search-and-replace ... but instead to propagate a `TimeZoneContext` context through dependency injection." The `System` KDoc adds that for library code this "is a strict requirement".

Two details on opt-ins. Implementing `TimeZoneDatabase` or `TimeZoneContext` yourself requires opting in to `ExperimentalForInheritanceTimeZoneApi`. `TimeZoneIdProvider` has no such marker. So a test can fake "the user is in New York" with a plain object and no opt-in, as the code below does.

A caching note from the KDoc: `TimeZoneContext.System` caches zone data "forever", so a tzdata update is only seen after the app restarts. `currentTimeZone()` also doesn't track changes: if the user changes the device time zone, you have to ask again.

## TransitionHandler: saying what a DST gap means

Every conversion from `LocalDateTime` to `Instant` now takes a `TransitionHandler`. 0.9.0 has four built-in handlers:

| Handler | Gap (02:30 doesn't exist) | Overlap (01:30 happens twice) |
|---|---|---|
| `USE_OFFSET_BEFORE` | Uses the old offset, so 02:30 becomes 03:30 | First occurrence, unless a preferred offset picks the second |
| `FIND_EARLIEST_VALID_TIME` | The moment of the transition (03:00) | Always the first occurrence |
| `REQUIRE_RESOLVED` | Throws | Throws, unless you pass the offset |
| `REJECT_TRANSITIONS` | Throws | Throws |

The KDoc says `USE_OFFSET_BEFORE` "is equivalent to the `java.time`'s default handling of transitions", and it is the default for calendar arithmetic, such as `Instant.plus(DateTimePeriod, zone)` and `until`. Those functions keep working and gained an optional `onTransition` parameter. Only `toInstant` lost its default.

`toInstant` also takes an optional `utcOffset`. If the time is regular, the offset is checked and a mismatch throws. If the time is in a transition, the offset is passed to the handler as `preferredOffset`. That is how you say "the second 01:30" when you stored the offset along with the local time.

The four handlers are stable. The interface method is not: writing your own handler requires opting in to `ExperimentalTransitionHandlerApi`, whose message says "The name `TransitionHandler` and the built-in implementations are stable."

New in 0.9.0 alongside this: `TimeZone.offsetInfoFor(dateTime)`, which returns `Regular`, `Gap` or `Overlap`, plus `standardOffsetAt`, `transitionsAfter` and `transitionsBefore`.

## The example: a daily reminder

A reminder is stored as the user entered it, a wall-clock time and a zone id. The scheduler gets its sources injected:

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

`FIND_EARLIEST_VALID_TIME` fits a reminder. On the spring-forward day, the user would rather get the 02:30 reminder at 03:00 than at 03:30. On the fall-back day, it fires at the first 01:30, not an hour later.

The build file and the driver program:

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

`settings.gradle.kts` only declares `mavenCentral()` and `gradlePluginPortal()`. Output of `gradle run`:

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

Here is what each part shows.

**`toString()` is now a debug string.** `America/New_York[JVM, version 2026f]` for the system zone, `America/New_York[TimeZoneContext.Bundled]` for the bundled one. The KDoc says: "Please replace your `toString` calls with `id` if your program relied on that." If you ever wrote `zone.toString()` into a Room column, DataStore, a URL or an analytics event, 0.9.0 writes something else there, and reading it back with `get` fails (`getOrNull` returned `null` above). Search for string templates too: `"$zone"` calls `toString()`.

**System and Bundled agree here, because this JDK also has 2026f.** On a device stuck on 2026c, the `System` column for Winnipeg and Havana would be -06:00 and -05:00, as the `zdump` output above shows. I did not run that on a device. The two zone objects are also not `equal` to each other: in a quick check, `System.get("America/New_York") == Bundled.get("America/New_York")` was `false`. The KDoc allows this. Zones from different databases "*may* be equal ... but it is not guaranteed." Don't mix sources in one comparison.

**Gap and overlap.** On March 14, 2027 in New York, 02:30 is a `Gap`. `USE_OFFSET_BEFORE` gives 07:30Z, which is 03:30 EDT. `FIND_EARLIEST_VALID_TIME` gives 07:00Z, which is 03:00 EDT. On November 7, 2027, 01:30 is an `Overlap`. Both lenient handlers pick 05:30Z, the first 01:30 (EDT). With `utcOffset = -05:00`, `USE_OFFSET_BEFORE` and `REQUIRE_RESOLVED` pick 06:30Z, the second one. `FIND_EARLIEST_VALID_TIME` ignores the offset, as its KDoc says.

**Context parameters.** 0.9.0 adds context-parameter versions of the zone-dependent functions, so `context(zone) { ... }` works. On KGP 2.5.0 it compiled without any extra compiler flag.

## Is anything different if I just suppress the warnings?

No. That is the reason the migration is safe to do step by step. I compiled the same old-style code against both versions:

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

On 0.8.0:

```text
toString: America/New_York
gap:      2027-03-14T07:30:00Z
overlap:  2027-11-07T05:30:00Z
with:     2027-03-14T03:00 2027-03-14T07:30:00Z
```

On 0.9.0, the code still compiles. It shows four deprecation warnings (file paths removed here):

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

The instants are identical. The deprecated `toInstant(zone)` is implemented as `toInstant(zone, TransitionHandler.USE_OFFSET_BEFORE)`, and that is also its `ReplaceWith`. The only change in output is `toString`, which got no warning. The old `with(zone) { ... }` style still compiles, because the member functions it used to call are now `HIDDEN` and context-parameter functions take their place.

## Trade-offs and limitations

- **Size.** The README says `kotlinx-datetime-zoneinfo` "takes 1 megabyte of space as of writing" and asks you to weigh that against the risk of stale data. The JVM jar I downloaded is 275,981 bytes compressed and 384,226 bytes uncompressed, with 618 `tzdb/` entries. I did not measure the size added to an APK.
- **You now own updates.** Bundled data is only as fresh as the artifact version you ship. Its version string (`2026f-spi.0.9.0`) puts the tzdata release first, and the README says it "is updated soon after the official announcement from IANA". Updating still means updating a dependency and releasing your app. On an up-to-date Android device, the system copy may be newer than yours.
- **Not tested on Android.** On the JVM, `Bundled` loads zones with `ClassLoader.getResourceAsStream("tzdb/<id>")`. Android packages Java resources from dependencies into the APK, but I did not check this on a device, with R8, or with resource shrinking.
- **The current zone id still comes from the device.** `Bundled.currentTimeZone()` throws `IllegalTimeZoneException` if the bundled data doesn't know the system's id.
- **Experimental parts.** Custom databases and custom handlers need opt-ins and "may change significantly".
- **Other breaking items in the changelog** that I did not test: binary compatibility with 0.6.x and earlier is broken by advanced deprecations (#671); system databases now return `FixedOffsetTimeZone` only for a predefined set of ids (#680); `TimeSource.asClock` was deprecated in favor of the same function in `kotlin.time` (#558). The API is also marked for the unused return value checker (#661).

## Takeaways

- Replace `zone.toString()` with `zone.id` everywhere you persist or compare zone names. This is the only change in 0.9.0 that alters output without a compiler warning.
- Inject a `TimeZoneDatabase`, a `TimeZoneIdProvider` or a `TimeZoneContext` instead of calling `TimeZoneContext.System` everywhere. Faking `TimeZoneIdProvider` in tests needs no opt-in.
- Pick a `TransitionHandler` for each `toInstant` call on purpose. `USE_OFFSET_BEFORE` keeps the old behavior. `FIND_EARLIEST_VALID_TIME` suits alarms and reminders. `REQUIRE_RESOLVED` suits user input that must be exact.
- Consider `TimeZoneContext.Bundled` if your users are on devices that no longer receive tz updates (Android 10's last patch was 2026c) and you deal with zones that changed since then. Weigh it against the size cost and the release cadence it ties you to.

## References

- kotlinx-datetime CHANGELOG (0.9.0 section): https://github.com/Kotlin/kotlinx-datetime/blob/master/CHANGELOG.md
- kotlinx-datetime README (`kotlinx-datetime-zoneinfo`, Android desugaring note): https://github.com/Kotlin/kotlinx-datetime/blob/master/README.md
- kotlinx-datetime source at the "Version 0.9.0" commit (`TimeZone.kt`, `TimeZoneContext.kt`, `TransitionHandler.kt`, `Annotations.kt`, `TimeZoneJvm.kt`, `BundledTimeZoneContext.kt`): https://github.com/Kotlin/kotlinx-datetime/tree/452b64d6f917daf19781031da7e6108fc618e237
- `kotlinx-datetime-jvm` 0.9.0 on Maven Central: https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-datetime-jvm/0.9.0/
- `kotlinx-datetime-zoneinfo-jvm` 2026f-spi.0.9.0 on Maven Central: https://repo1.maven.org/maven2/org/jetbrains/kotlinx/kotlinx-datetime-zoneinfo-jvm/2026f-spi.0.9.0/
- IANA tz database NEWS (2026c to 2026f): https://data.iana.org/time-zones/tzdb/NEWS
- IANA tzdata releases: https://data.iana.org/time-zones/releases/
- Android Open Source Project, Time zone rules: https://source.android.com/docs/core/permissions/timezone-rules
- Android Open Source Project, Time zone module: https://source.android.com/docs/core/ota/modular-system/timezone
- Kotlin docs, unused return value checker: https://kotlinlang.org/docs/unused-return-value-checker.html
