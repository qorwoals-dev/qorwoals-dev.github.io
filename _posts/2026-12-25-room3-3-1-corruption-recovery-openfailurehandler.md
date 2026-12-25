---
title: "Room 3.1 corruption recovery: allowDataLossOnRecovery, OpenFailureHandler, and the Android driver that deletes the file first"
tags: [android, room, sqlite, jetpack]
---

A database file can become unreadable on a real phone: a storage fault, a bad backup restore, a file copied in by hand. What your app does next is usually decided by a library default you never chose. Room 3.1, now at release candidate, adds two builder options for that moment: `allowDataLossOnRecovery()` and `setOpenFailureHandler()`. I built a small project, broke the database file on purpose, and watched which code actually ran.

The short version: with `BundledSQLiteDriver`, the two options behave as documented. With the default Android driver, a corrupted file is deleted by the Android framework before Room's new options are ever consulted, whether you opted in to data loss or not. The rest of this post shows how I got there and what I would change in an app.

## Background: where these APIs come from

Room 3 is the Kotlin Multiplatform successor of Room, published under the new package and Maven group `androidx.room3`. An earlier post on this blog covered its `@Upsert` change. The stable line is 3.0.3. Version 3.1.0-rc01 was released on December 18, 2026, together with `androidx.sqlite` 2.8.0-rc01. The Google Maven artifacts carry that date: `room3-runtime-android-3.1.0-rc01.aar` has `Last-Modified: Fri, 18 Dec 2026 17:01:16 GMT`.

The two APIs arrived in different pre-releases of 3.1:

- 3.1.0-alpha03 (October 21, 2026): "Added `allowDataLossOnRecovery()` to `RoomDatabase.Builder` to allow recovering from database opening and corruption failures."
- 3.1.0-rc01 (December 18, 2026): "Added `OpenFailureHandler` and `RoomDatabase.Builder.setOpenFailureHandler` to handle initial database open and configuration failures."

It's unusual to add API in an RC, so treat the details as able to change before 3.1.0 is final. I compared the rc01 sources jar with today's `androidx-main` and found no difference in the files discussed here (`RoomConnectionManager.kt`, `OpenFailureHandler.kt`, and `AndroidSQLiteDriver.android.kt` in `sqlite-framework`).

## How Room opens a database in 3.1

Everything below happens once per `RoomDatabase` instance, on the first connection: Room opens lazily, so this runs on the first DAO call, not in `build()`. I read the logic in `BaseRoomConnectionManager` (common code, shared by every platform).

1. **Open and verify.** Room calls `driver.open(fileName)` and immediately runs `PRAGMA schema_version`. The source comment says that query is "just for checking corruptions".
2. **Retry once.** If that fails, Room waits 500 ms and tries again.
3. **Delete if allowed.** If the second attempt also fails, Room deletes the files only when all three of these hold: the error is an `androidx.sqlite.SQLiteException`, the database is not `:memory:`, and `allowDataLossOnRecovery` is on. It then deletes `notes.db`, `-wal`, `-shm` and `-journal` and opens once more. Otherwise the error is rethrown.
4. **Configure.** On the new connection Room sets the journal mode, `synchronous` and the busy timeout, then creates the tables or runs migrations, then calls `onOpen`. A missing migration fails here, with an `IllegalStateException`.
5. **Ask the handler.** Steps 1–4 are wrapped in `retryOnOpenFailure`. If they throw any `Exception` other than `CancellationException` and an `OpenFailureHandler` is set, Room calls `onOpenFailure(exception)`. If the handler returns normally, Room runs steps 1–4 one more time. If the handler throws, that exception goes to the caller.

The KDoc of `setOpenFailureHandler` describes the same order: data-loss recovery for corrupt files first, then the destructive-migration fallbacks, then your handler. `OpenFailureHandler` itself is a `fun interface` with one `suspend fun onOpenFailure(exception: Exception)`. Its KDoc adds four rules. Room rolls back and closes any open connection before the call. Other database operations wait while the handler runs. You must not touch the `RoomDatabase` from inside the handler. And a handler that runs longer than the connection pool timeout (30 seconds by default, see `setConnectionPoolTimeout`) "may be cancelled and restarted". If the database still didn't open, the next database operation "starts over and calls `onOpenFailure` on failure".

Two consequences follow from the code. First, this machinery only covers **opening**: once `PRAGMA schema_version` passes, a corrupted page found later by a query is just an exception from that query. Second, step 1 only sees the error if the **driver** passes it up. That second point is where Android differs.

## The Android driver handles corruption on its own

On Android, if you don't call `setDriver`, Room's builder uses `AndroidSQLiteDriver` (the `build()` source says "No driver, use default one for Android"). In `sqlite-framework` 2.8.0-rc01 its `open` is two lines:

```kotlin
override fun open(fileName: String): SQLiteConnection {
    val database = SQLiteDatabase.openOrCreateDatabase(fileName, null)
    return SupportSQLiteConnection(FrameworkSQLiteDatabase(database))
}
```

This two-argument overload takes a path and a `CursorFactory` (here `null`). In the framework source it calls `openDatabase(path, factory, CREATE_IF_NECESSARY, null)`, so no `DatabaseErrorHandler` is passed, and the `SQLiteDatabase` constructor uses `new DefaultDatabaseErrorHandler()` in its place. The framework reference describes the same rule: if null is specified for the handler, "this class is used as the default". The reference page doesn't say what that class does. The AOSP source does. In `onCorruption`, if the database isn't open yet, it deletes the database file. If the database is open, it closes it and deletes the file (or the attached databases' files). `SQLiteDatabase.open()` catches a corruption error, calls `onCorruption()`, and opens again.

So on the default driver, a corrupted file is usually gone before Room's step 1 sees any error. Here is the experiment.

## Code: the experiment

Versions: room3 3.1.0-rc01 with KSP 2.3.16, `androidx.sqlite` 2.8.0-rc01, AGP 9.5.3 with built-in Kotlin, Gradle 9.9.4, Kotlin Gradle plugin 2.5.0 (the root project declares `kotlin("jvm") version "2.5.0"`, and AGP's built-in Kotlin resolved to the same plugin), compileSdk 37.2, Robolectric 4.18.1 on API 24 and API 37, OpenJDK 21. The project has two modules. `:app` is an Android app tested under Robolectric with the default driver. `:jvm` is a plain Kotlin/JVM program that uses `BundledSQLiteDriver`. The three shared source files below are byte-identical copies in both modules.

`app/build.gradle.kts`:

```kotlin
plugins {
    id("com.android.application")
    id("com.google.devtools.ksp")
}

android {
    namespace = "demo.recovery"
    compileSdk { version = release(37) { minorApiLevel = 2 } }
    defaultConfig {
        applicationId = "demo.recovery"
        minSdk = 24
        targetSdk = 37
    }
}

dependencies {
    implementation("androidx.room3:room3-runtime:3.1.0-rc01")
    ksp("androidx.room3:room3-compiler:3.1.0-rc01")

    testImplementation("junit:junit:4.13.2")
    testImplementation("androidx.test:core:1.7.0")
    testImplementation("org.robolectric:robolectric:4.18.1")
}

tasks.withType<Test>().configureEach {
    // Only needed here because repo1.maven.org answered HTTP 429 to Robolectric's downloads.
    systemProperty(
        "robolectric.dependency.repo.url",
        "https://maven-central.storage-download.googleapis.com/maven2",
    )
}
```

`jvm/build.gradle.kts`:

```kotlin
plugins {
    kotlin("jvm")
    id("com.google.devtools.ksp")
    application
}

dependencies {
    implementation("androidx.room3:room3-runtime:3.1.0-rc01")
    implementation("androidx.sqlite:sqlite-bundled:2.8.0-rc01")
    ksp("androidx.room3:room3-compiler:3.1.0-rc01")
}

kotlin { jvmToolchain(21) }
application { mainClass.set("demo.MainKt") }
```

The database has a version 2 twin with no migration, so I can cause a failure that is not corruption:

```kotlin
package demo

import androidx.room3.Dao
import androidx.room3.Database
import androidx.room3.Entity
import androidx.room3.Insert
import androidx.room3.PrimaryKey
import androidx.room3.Query
import androidx.room3.RoomDatabase

@Entity
data class Note(@PrimaryKey val id: Long, val text: String)

@Dao
interface NoteDao {
    @Insert suspend fun insertAll(notes: List<Note>)
    @Query("SELECT count(*) FROM Note") suspend fun count(): Int
}

@Database(entities = [Note::class], version = 1, exportSchema = false)
abstract class NotesDb : RoomDatabase() {
    abstract fun dao(): NoteDao
}

// Same schema, version bumped without a Migration: used to trigger a non-corruption failure.
@Database(entities = [Note::class], version = 2, exportSchema = false)
abstract class NotesDbV2 : RoomDatabase() {
    abstract fun dao(): NoteDao
}
```

The handler is the part I'd consider keeping in an app. It only acts on SQLite-level errors. It moves the broken files aside instead of deleting them, so you can still inspect them later, and then lets Room retry with a fresh file. A missing migration is a bug in the app, not something to fix by throwing data away, so the handler rethrows it:

```kotlin
package demo

import androidx.room3.OpenFailureHandler
import androidx.sqlite.SQLiteException
import java.io.File

/**
 * On an SQLite-level open failure, moves the database file and its companion files into
 * `quarantine/<timestamp>/` next to it, reports where they went, and returns so that Room
 * retries once with a fresh file. Every other failure (for example a missing migration)
 * is rethrown unchanged.
 */
class QuarantineOnOpenFailure(
    private val dbFile: File,
    private val report: (Exception, File) -> Unit,
) : OpenFailureHandler {

    override suspend fun onOpenFailure(exception: Exception) {
        if (exception !is SQLiteException) throw exception
        val dir = File(dbFile.parentFile, "quarantine/${System.currentTimeMillis()}")
        if (!dir.mkdirs()) throw exception
        for (suffix in listOf("", "-wal", "-shm", "-journal")) {
            val file = File(dbFile.path + suffix)
            if (file.exists() && !file.renameTo(File(dir, file.name))) throw exception
        }
        report(exception, dir)
    }
}
```

Two ways to break a file: overwrite the first page (which holds the `SQLite format 3` header), or overwrite one page in the middle so the header stays valid:

```kotlin
package demo

import java.io.File
import java.io.RandomAccessFile

/** Overwrites the first page, including the "SQLite format 3" header. */
fun File.corruptHeader() = RandomAccessFile(this, "rw").use { it.write(ByteArray(4096) { 0x41 }) }

/** Overwrites one 4 KiB page in the middle of the file; the header stays valid. */
fun File.corruptMiddlePage() = RandomAccessFile(this, "rw").use {
    it.seek(length() / 2 / 4096 * 4096)
    it.write(ByteArray(4096) { 0x41 })
}

val sampleNotes = List(2_000) { Note(it.toLong(), "note $it ".repeat(20)) }
```

### With BundledSQLiteDriver (JVM)

```kotlin
package demo

import androidx.room3.Room
import androidx.room3.RoomDatabase
import androidx.sqlite.driver.bundled.BundledSQLiteDriver
import kotlinx.coroutines.runBlocking
import java.io.File
import kotlin.time.measureTimedValue

fun open(file: File, configure: RoomDatabase.Builder<NotesDb>.() -> Unit = {}): NotesDb =
    Room.databaseBuilder<NotesDb>(file.path)
        .setDriver(BundledSQLiteDriver())
        .apply(configure)
        .build()

suspend fun countOrError(db: NotesDb): String {
    val (result, took) = measureTimedValue {
        try { "count=${db.dao().count()}" } catch (e: Exception) { "${e::class.simpleName}: ${e.message}" }
    }
    return "$result (${took.inWholeMilliseconds} ms)"
}

suspend fun fresh(dir: File): File {
    dir.deleteRecursively(); dir.mkdirs()
    val file = File(dir, "notes.db")
    open(file).apply { dao().insertAll(sampleNotes); close() }
    return file
}

fun main() = runBlocking {
    val root = File("build/demo")

    var file = fresh(File(root, "a")).apply { corruptHeader() }
    println("A. header corrupt, defaults:        " + countOrError(open(file)))
    println("   file still there: ${file.exists()}, ${file.length()} bytes")

    file = fresh(File(root, "b")).apply { corruptHeader() }
    println("B. header corrupt, allowDataLoss:   " +
        countOrError(open(file) { allowDataLossOnRecovery() }))

    file = fresh(File(root, "c")).apply { corruptHeader() }
    val handler = QuarantineOnOpenFailure(file) { e, dir ->
        println("   handler: ${e.message} -> moved to ${dir.relativeTo(root)}: ${dir.list()!!.sorted()}")
    }
    println("C. header corrupt, quarantine:      " +
        countOrError(open(file) { setOpenFailureHandler(handler) }))

    file = fresh(File(root, "d")).apply { corruptMiddlePage() }
    val db = open(file) { allowDataLossOnRecovery(); setOpenFailureHandler(handler) }
    println("D. middle page corrupt, both set:   " + countOrError(db))
    println("   again:                           " + countOrError(db))
    println("   file still there: ${file.exists()}, ${file.length()} bytes")
}
```

Output of `gradle :jvm:run` (the quarantine folder name is a timestamp, so it changes on every run):

```text
A. header corrupt, defaults:        SQLiteException: Error code: 26, message: file is not a database (506 ms)
   file still there: true, 425984 bytes
B. header corrupt, allowDataLoss:   count=0 (510 ms)
   handler: Error code: 26, message: file is not a database -> moved to c/quarantine/1798153170297: [notes.db]
C. header corrupt, quarantine:      count=0 (529 ms)
D. middle page corrupt, both set:   SQLiteException: Error code: 11, message: database disk image is malformed (5 ms)
   again:                           SQLiteException: Error code: 11, message: database disk image is malformed (1 ms)
   file still there: true, 425984 bytes
```

This matches the source. A: the default is to fail loudly and keep the file, after the 500 ms retry. B: with the flag, Room deletes the file and recreates an empty database. C: without the flag, the handler gets `SQLITE_NOTADB` (26), moves the file, and Room's retry succeeds. D: the header is fine, so opening succeeds and neither option runs. Every query that reaches the bad page fails with `SQLITE_CORRUPT` (11), and the file stays as it is.

### With the default Android driver (Robolectric)

```kotlin
package demo

import android.content.Context
import androidx.room3.Room
import androidx.room3.RoomDatabase
import androidx.test.core.app.ApplicationProvider
import kotlinx.coroutines.runBlocking
import org.junit.Assert.assertEquals
import org.junit.Assert.assertFalse
import org.junit.Assert.assertTrue
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.RobolectricTestRunner
import org.robolectric.annotation.Config
import org.robolectric.shadows.ShadowLog

@RunWith(RobolectricTestRunner::class)
@Config(sdk = [24, 37])
class RecoveryTest {
    private val context: Context = ApplicationProvider.getApplicationContext()
    private val file = context.getDatabasePath("notes.db")
    private var handlerCalls = 0
    private val handler = QuarantineOnOpenFailure(file) { _, _ -> }

    // Default driver on Android: AndroidSQLiteDriver. No allowDataLossOnRecovery() anywhere.
    private fun open(): NotesDb = Room.databaseBuilder<NotesDb>(context, "notes.db")
        .setOpenFailureHandler { e -> handlerCalls++; handler.onOpenFailure(e) }
        .build()

    private fun seed() = runBlocking { open().apply { dao().insertAll(sampleNotes); close() } }

    @Test
    fun headerCorruption_isWipedBeforeRoomSeesIt() = runBlocking {
        ShadowLog.stream = System.out
        seed()
        file.corruptHeader()

        val db = open()
        assertEquals(0, db.dao().count())    // no exception, all 2,000 notes are gone
        assertEquals(0, handlerCalls)        // Room's handler was never asked
        db.close()
    }

    @Test
    fun pageCorruption_throwsDeletesFileAndBreaksInstance() = runBlocking {
        ShadowLog.stream = System.out
        seed()
        file.corruptMiddlePage()

        val db = open()
        val first = runCatching { db.dao().count() }.exceptionOrNull()
        println("first query:  $first")
        assertFalse(file.exists())           // the framework already deleted notes.db
        val second = runCatching { db.dao().count() }.exceptionOrNull()
        println("second query: $second")
        assertEquals(0, handlerCalls)
        db.close()

        assertEquals(0, open().dao().count()) // a new instance starts from an empty file
    }

    @Test
    fun missingMigration_handlerRethrows_andRunsAgainOnNextCall() = runBlocking {
        seed()
        val db = Room.databaseBuilder<NotesDbV2>(context, "notes.db")
            .setOpenFailureHandler { e -> handlerCalls++; handler.onOpenFailure(e) }
            .build()

        repeat(2) {
            val e = runCatching { db.dao().count() }.exceptionOrNull()
            println("call ${it + 1}: ${e?.javaClass?.simpleName}, handler calls = $handlerCalls")
        }
        assertEquals(2, handlerCalls)
        assertTrue(file.exists())            // nothing was moved: not an SQLiteException
        db.close()
    }
}
```

`gradle clean :app:testDebugUnitTest :app:assembleDebug :jvm:run` passed: 6 test runs (3 tests × API 24 and 37), 0 failures. Relevant lines from the API 37 run (temporary paths shortened to `<tmp>`, `DB wipe detected` lines omitted):

```text
headerCorruption_isWipedBeforeRoomSeesIt
    E/SQLiteDatabase: Database corruption detected in open()
    E/DefaultDatabaseErrorHandler: Corruption reported by sqlite on database: <tmp>/databases/notes.db
    E/DefaultDatabaseErrorHandler: deleting the database file: <tmp>/databases/notes.db
pageCorruption_throwsDeletesFileAndBreaksInstance
    E/DefaultDatabaseErrorHandler: Corruption reported by sqlite on database: <tmp>/databases/notes.db
    E/DefaultDatabaseErrorHandler: deleting the database file: <tmp>/databases/notes.db
    first query:  android.database.sqlite.SQLiteDatabaseCorruptException: database disk image is malformed (code 11 SQLITE_CORRUPT)
    second query: android.database.SQLException: Error code: 21, message: connection is closed
missingMigration_handlerRethrows_andRunsAgainOnNextCall
    call 1: IllegalStateException, handler calls = 1
    call 2: IllegalStateException, handler calls = 2
```

Compared with the JVM run:

- **Header corruption:** no exception, no handler call, and an empty database. This happens without `allowDataLossOnRecovery()`. The framework's handler deleted the file inside `openOrCreateDatabase`, so Room received a healthy, empty file.
- **Page corruption:** the first query throws `SQLiteDatabaseCorruptException`, and while doing so the framework deletes the file. The same `RoomDatabase` instance then fails every call with "connection is closed", because the framework's handler closed the database (its source says this "will cause subsequent operations to fail"). The next instance starts from an empty file. On the bundled driver, the same damage left the file in place and only the queries failed.
- **Missing migration:** the handler works the same on both drivers. It saw the `IllegalStateException` ("A migration from 1 to 2 was required but not found…"), rethrew it, and was called again on the next DAO call, as the KDoc says.

## Trade-offs and when to use what

My opinions follow, based on the runs above.

- **If you stay on the default Android driver,** `allowDataLossOnRecovery()` and a corruption-focused `OpenFailureHandler` change little: the framework's corruption handler gets there first. Assume that corruption means silent data loss, and plan for it. Keep important data synced to a server, or back it up somewhere you can restore from. The handler is still useful for non-corruption failures, such as a missing migration or an exception thrown in your `Callback`.
- **If you use `BundledSQLiteDriver`** (the driver the [SQLite KMP page](https://developer.android.com/kotlin/multiplatform/sqlite) recommends), the default is now safe but strict. A corrupt file makes every first database call fail after about half a second, and the app stays broken until you act. Pick one of the two options. The flag is the one-liner. A handler like `QuarantineOnOpenFailure` keeps the evidence and lets you report it. I didn't run the bundled driver on an Android device or under Robolectric (its Android artifact ships device `.so` files only). The JVM result reflects the same common Room code, but that's reasoning, not a measurement.
- **Neither option covers corruption found after opening.** Both drivers passed the `PRAGMA schema_version` check with a damaged middle page. If you need to detect that, you have to run something like `PRAGMA quick_check` yourself. I haven't measured what that costs on a large database.
- **Keep the handler fast and side-effect-safe.** All other operations wait for it, and it may be cancelled and restarted if it takes longer than the connection pool timeout. Renaming files is fine. Uploading the corrupt file from inside the handler is not; queue that work instead.
- **It's an RC.** The handler API appeared in rc01, so check the 3.1.0 stable notes before you depend on its exact behavior.

One limitation of my setup: Robolectric runs the real framework `SQLiteDatabase` and `DefaultDatabaseErrorHandler` Java code with a host build of SQLite. That's close to a device, but it isn't one. I didn't test on a phone or an emulator.

## Takeaways

- Room 3.1.0-rc01 (December 18, 2026) adds `allowDataLossOnRecovery()` (since alpha03) and `setOpenFailureHandler()` (rc01). Both act only while the first connection is opened and configured.
- Room's order is: verify with `PRAGMA schema_version`, retry after 500 ms, delete if the flag is on and the error is an `SQLiteException`, run migrations, then call your handler and retry once.
- The default `AndroidSQLiteDriver` opens with the framework's `DefaultDatabaseErrorHandler`, which deletes corrupt files on its own. With it, header corruption becomes an empty database without any exception, and later corruption kills the `RoomDatabase` instance and deletes the file.
- With `BundledSQLiteDriver`, nothing is deleted unless you opt in. Use the flag, or a handler that quarantines the file and rethrows anything that isn't an `SQLiteException`.

## References

- Room3 release notes (3.1.0-rc01 and 3.1.0-alpha03 entries): https://developer.android.com/jetpack/androidx/releases/room3
- `OpenFailureHandler` reference: https://developer.android.com/reference/kotlin/androidx/room3/OpenFailureHandler
- `RoomDatabase.Builder` reference (`allowDataLossOnRecovery`, `setOpenFailureHandler`): https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.Builder
- Room open/recovery logic, `RoomConnectionManager.kt`: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/room3/room3-runtime/src/commonMain/kotlin/androidx/room3/RoomConnectionManager.kt
- `AndroidSQLiteDriver` source: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/sqlite/sqlite-framework/src/androidMain/kotlin/androidx/sqlite/driver/AndroidSQLiteDriver.android.kt
- `DefaultDatabaseErrorHandler` reference: https://developer.android.com/reference/android/database/DefaultDatabaseErrorHandler
- `DefaultDatabaseErrorHandler` source: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/database/DefaultDatabaseErrorHandler.java
- `SQLiteDatabase` source (`open()` and corruption handling): https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/database/sqlite/SQLiteDatabase.java
- SQLite drivers for Kotlin Multiplatform: https://developer.android.com/kotlin/multiplatform/sqlite
