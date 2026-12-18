---
title: "Room 3.1 @Upsert goes native: faster ON CONFLICT upserts, and the UNIQUE conflicts that now throw"
tags: [android, room, sqlite, kotlin]
---

On December 18, 2026, `androidx.room3:room3-*:3.1.0-rc01` shipped. Most of its release notes are bug fixes, but one entry changes behavior you can see from app code. `@Upsert` DAO functions now run SQLite's own `INSERT ... ON CONFLICT` statement when the database engine is SQLite 3.24.0 or newer. Before, they used a try-insert, catch, then update fallback. The release notes add: "On SQLite 3.24.0+, `@Upsert` conflicts on secondary `UNIQUE` indices with a new primary key now throw `SQLiteException` instead of being ignored or returning -1."

That sentence matters if you have a table with a unique column other than the primary key, such as an email, an external ID or a slug. Some writes that used to vanish silently will now throw. It also means the same Room version can act two ways depending on the device, because the native path is only used where the SQLite engine is new enough.

This post explains why the behavior changed, shows it before and after with a small program on the JVM, and covers what to do in your DAOs.

## Versions and what I ran

| Item | Version |
|---|---|
| Room 3 | `androidx.room3:room3-runtime` / `room3-compiler` **3.1.0-rc01** (compared with **3.1.0-alpha04**) |
| SQLite driver | `androidx.sqlite:sqlite-bundled` 2.8.0-rc01 (2.8.0-alpha04 for the alpha run); `sqlite_version()` reports 3.53.4 |
| Kotlin / KSP | Kotlin Gradle plugin 2.5.0, KSP 2.3.16 |
| Build / JDK | Gradle 8.14.3, OpenJDK 21.0.13 |
| Source read | AndroidX commits `ea5fd98` (November 16, 2026) and `c366e94` (November 18, 2026) |

Everything below ran on the JVM with `BundledSQLiteDriver`. I did not run it on an Android device or emulator. The Android-specific statements come from the Room source and the Android documentation, and I note where that is the case.

The change is in **Room 3** (`androidx.room3`) only. The Room 2.x release notes (latest stable 2.8.5) say nothing about it.

## Background: how @Upsert used to work

`@Upsert` means "insert this entity, or update it if it already exists". Until this release, Room's runtime class `EntityUpsertAdapter` did that in two steps:

1. Run a plain `INSERT INTO users (...) VALUES (...)`.
2. If it throws a `SQLiteException`, check that the error is a uniqueness error. The check looks for the codes `2067` (`SQLITE_CONSTRAINT_UNIQUE`) or `1555` (`SQLITE_CONSTRAINT_PRIMARYKEY`), or the word "unique" in the message. If it is, run `UPDATE users SET ... WHERE id = ?`.

Step 2 doesn't know *which* unique constraint failed. Suppose row `id = 1` already has `email = ada@example.com`, and you upsert `User(id = 2, email = "ada@example.com")`. The insert fails on the email index. The fallback then runs `UPDATE ... WHERE id = 2`, which matches no rows, and the call returns normally. Nothing was written and no error was raised. For row-ID-returning upserts the result was `-1`, which is the same value Room returns for a real update. The caller couldn't tell "updated" apart from "dropped".

The fallback is also slow. Every conflict throws and catches an exception and rolls back a statement.

## What 3.1.0-rc01 does instead

Two AndroidX commits make the change. Both carry bug `b/578438482`.

**Commit `ea5fd98`, for functions that return `Unit`.** The Room compiler now generates two extra SQL strings per upsertable entity and passes them to `EntityUpsertAdapter`. This is from the `UserDao_Impl.kt` that KSP generated for my test entity:

```text
INSERT INTO `users` (`id`,`email`,`name`) VALUES (?,?,?)
  ON CONFLICT (`id`) DO UPDATE SET `email` = excluded.`email`,`name` = excluded.`name`

INSERT INTO `users` (`id`,`email`,`name`) VALUES (?,?,?)
  ON CONFLICT (`id`) DO NOTHING
```

The **conflict target is always the primary key**. In `EntityUpsertAdapterWriter`, the target is built from `entity.primaryKey.columnNames`, and the `SET` list is every non-primary-key column. Virtual tables, such as FTS tables, and entities with no primary-key columns get `null` for both strings. Those keep the old fallback. An entity whose columns are all primary key gets the `DO NOTHING` form for both, since there is nothing to update.

At runtime the adapter decides once which path to use. It runs `SELECT sqlite_version()` on the first upsert and caches the result in a field, comparing it with `SQLiteVersion(3, 24, 0)`. SQLite added UPSERT syntax in 3.24.0 (2018-06-04).

**Commit `c366e94`, for functions that return row IDs** (`Long`, `List<Long>`, `LongArray` and so on). These can't use `DO UPDATE`. In the adapter's KDoc, Room explains that SQLite reports `changes() == 1` for both an insert and an update. It also leaves `last_insert_rowid()` unchanged on an update. So the native path runs the `DO NOTHING` statement and then `SELECT changes(), last_insert_rowid()`. If one row changed, the new row ID is returned. If none changed, there was a primary-key conflict: Room runs the generated `UPDATE` and returns `-1`, so the old return contract is kept.

**Why secondary conflicts now throw.** This isn't a choice Room made. It's how SQLite defines UPSERT. The SQLite documentation says that if the insert "would cause the conflict target uniqueness constraint to fail", then the `DO NOTHING` or `DO UPDATE` runs instead. Any other constraint failure is handled normally, which by default means the statement aborts. Room's conflict target is the primary key. An `email` collision is not that constraint, so SQLite raises `SQLITE_CONSTRAINT_UNIQUE` and Room passes it on.

The commit messages give one more reason for the change: speed. These figures are local Pixel 10 runs reported by the author. They are not part of any published benchmark suite, and I did not reproduce them:

- non-returning upsert of 100 *existing* rows: about 0.5 ms instead of 8–11 ms (one run, Android and bundled drivers)
- row-ID-returning upserts of 250 conflicting rows in WAL mode: 21.91 → 3.96 ms on `BundledSQLiteDriver`, and 22.99 → 6.74 ms on `AndroidSQLiteDriver`
- upserting *new* rows: 19–30% faster on the Android driver, and about the same on the bundled driver (2–8% slower in that run)

## Seeing it: one program, two Room versions

The build file takes the Room version as a Gradle property, so the same code runs against both releases:

```kotlin
// build.gradle.kts
plugins {
    kotlin("jvm") version "2.5.0"
    id("com.google.devtools.ksp") version "2.3.16"
    application
}

// Switch with -Proom=3.1.0-alpha04 to compare against the previous release.
val room = providers.gradleProperty("room").getOrElse("3.1.0-rc01")
val sqlite = providers.gradleProperty("sqlite").getOrElse("2.8.0-rc01")

dependencies {
    implementation("androidx.room3:room3-runtime:$room")
    implementation("androidx.sqlite:sqlite-bundled:$sqlite")
    ksp("androidx.room3:room3-compiler:$room")
}

kotlin { jvmToolchain(21) }
application { mainClass.set("demo.MainKt") }
```

`settings.gradle.kts` only declares `google()` and `mavenCentral()` (plus `gradlePluginPortal()` for plugins). The program has one entity with a unique `email` index:

```kotlin
package demo

import androidx.room3.Dao
import androidx.room3.Database
import androidx.room3.Entity
import androidx.room3.Index
import androidx.room3.PrimaryKey
import androidx.room3.Query
import androidx.room3.Room
import androidx.room3.RoomDatabase
import androidx.room3.Upsert
import androidx.sqlite.SQLiteException
import androidx.sqlite.driver.bundled.BundledSQLiteDriver
import kotlinx.coroutines.runBlocking

@Entity(tableName = "users", indices = [Index(value = ["email"], unique = true)])
data class User(
    @PrimaryKey val id: Long,
    val email: String,
    val name: String,
)

@Dao
interface UserDao {
    @Upsert suspend fun upsert(user: User)
    @Upsert suspend fun upsertAll(users: List<User>)
    @Upsert suspend fun upsertReturningId(user: User): Long

    @Query(
        "INSERT INTO users (id, email, name) VALUES (:id, :email, :name) " +
            "ON CONFLICT (email) DO UPDATE SET name = excluded.name"
    )
    suspend fun upsertByEmail(id: Long, email: String, name: String)

    @Query("SELECT * FROM users ORDER BY id")
    suspend fun all(): List<User>

    @Query("SELECT sqlite_version()")
    suspend fun sqliteVersion(): String
}

@Database(entities = [User::class], version = 1, exportSchema = false)
abstract class AppDatabase : RoomDatabase() {
    abstract fun userDao(): UserDao
}

suspend fun attempt(label: String, block: suspend () -> Any?) {
    val result = try {
        "returned ${block()}"
    } catch (e: SQLiteException) {
        "threw SQLiteException: ${e.message}"
    }
    println("$label -> $result")
}

fun main() = runBlocking {
    val db = Room.inMemoryDatabaseBuilder<AppDatabase>()
        .setDriver(BundledSQLiteDriver())
        .build()
    val dao = db.userDao()
    println("SQLite ${dao.sqliteVersion()}")

    attempt("1. insert id=1") { dao.upsert(User(1, "ada@example.com", "Ada")) }
    attempt("2. same id, new name") { dao.upsert(User(1, "ada@example.com", "Ada L.")) }
    attempt("3. new id, taken email") { dao.upsert(User(2, "ada@example.com", "Mallory")) }
    attempt("4. new id, taken email, returning id") {
        dao.upsertReturningId(User(3, "ada@example.com", "Eve"))
    }
    attempt("5. insert id=4, returning id") { dao.upsertReturningId(User(4, "bob@example.com", "Bob")) }
    attempt("6. update id=4, returning id") { dao.upsertReturningId(User(4, "bob@example.com", "Bob B.")) }
    attempt("7. batch with one bad row") {
        dao.upsertAll(
            listOf(
                User(5, "cy@example.com", "Cy"),
                User(6, "bob@example.com", "Bobby"),
                User(7, "di@example.com", "Di"),
            )
        )
    }
    attempt("8. merge on email") { dao.upsertByEmail(9, "ada@example.com", "Ada Lovelace") }
    dao.all().forEach { println("  $it") }
    db.close()
}
```

Output with `gradle run -Proom=3.1.0-alpha04 -Psqlite=2.8.0-alpha04`:

```text
SQLite 3.53.4
1. insert id=1 -> returned kotlin.Unit
2. same id, new name -> returned kotlin.Unit
3. new id, taken email -> returned kotlin.Unit
4. new id, taken email, returning id -> returned -1
5. insert id=4, returning id -> returned 4
6. update id=4, returning id -> returned -1
7. batch with one bad row -> returned kotlin.Unit
8. merge on email -> returned kotlin.Unit
  User(id=1, email=ada@example.com, name=Ada Lovelace)
  User(id=4, email=bob@example.com, name=Bob B.)
  User(id=5, email=cy@example.com, name=Cy)
  User(id=7, email=di@example.com, name=Di)
```

Output with `gradle run` (3.1.0-rc01):

```text
SQLite 3.53.4
1. insert id=1 -> returned kotlin.Unit
2. same id, new name -> returned kotlin.Unit
3. new id, taken email -> threw SQLiteException: Error code: 2067, message: UNIQUE constraint failed: users.email
4. new id, taken email, returning id -> threw SQLiteException: Error code: 2067, message: UNIQUE constraint failed: users.email
5. insert id=4, returning id -> returned 4
6. update id=4, returning id -> returned -1
7. batch with one bad row -> threw SQLiteException: Error code: 2067, message: UNIQUE constraint failed: users.email
8. merge on email -> returned kotlin.Unit
  User(id=1, email=ada@example.com, name=Ada Lovelace)
  User(id=4, email=bob@example.com, name=Bob B.)
```

Here is what the two runs show:

- **Cases 1, 2, 5 and 6 are the same in both versions.** Ordinary inserts and primary-key updates behave as before, and a row-ID upsert still returns `-1` for an update.
- **Cases 3 and 4 used to fail silently.** In alpha04, Mallory and Eve were never written, yet the calls "succeeded", and case 4 returned the same `-1` as the real update in case 6. In rc01 both throw `UNIQUE constraint failed: users.email`.
- **Case 7 is the one most likely to surprise you.** The generated `upsertAll` runs inside one transaction: `performSuspending(__db, false, true)`, where the last argument is `inTransaction`. In alpha04, Bobby (id 6) was dropped and Cy and Di were committed. In rc01, the exception rolls back the whole batch, so neither Cy nor Di is in the table. If you sync server pages with `upsertAll`, a single duplicate email now costs you the whole page rather than one row.
- **Case 8 works in both.** Room's query parser accepts an upsert clause in a `@Query`, so if the email is the identity you mean, you can say so.

## The device matters: one Room version, two behaviors

The native path depends on the SQLite *engine*, not on the Room version:

- With `BundledSQLiteDriver`, Room ships its own SQLite (3.53.4 in 2.8.0-rc01), so you always get the native path.
- With `AndroidSQLiteDriver`, Room uses the platform's SQLite. The Android `android.database.sqlite` docs list SQLite 3.22 for API 28 and 3.28 for API 30. API 29 isn't listed, and the docs say an unlisted release uses the version from the next-lower listed one. So API 29 and below should take the old fallback, and API 30 and above the new path. This matches the release note's "such as Android API 30+". The same page also warns that some device makers ship different SQLite versions. That is why Room checks `sqlite_version()` at runtime instead of the API level.

If your `minSdk` is below 30 and you use the Android driver, the same APK can therefore silently drop a duplicate-email upsert on one phone and throw on another. I couldn't test the Android driver on a device, so this comes from reading the source and the docs, not from a run.

On Android, `androidx.sqlite.SQLiteException` is a type alias for `android.database.SQLException`. Platform constraint errors such as `SQLiteConstraintException` are subclasses of it, so `catch (e: SQLiteException)` in common code catches the new errors on both drivers.

## What to do in your DAOs

First, check whether this affects you. Look for every `@Upsert` on an entity that has a `unique = true` index, or a `UNIQUE` column in a migration, on a column that isn't the primary key. If there are none, the change is a free speedup.

If there are some, decide what a collision *should* mean and write that down in code. Don't rely on either version's default.

- **"The natural key is the identity."** Upsert on it explicitly, as in case 8, with `INSERT ... ON CONFLICT (email) DO UPDATE SET ...` in a `@Query`. This needs SQLite 3.24+, so on API 29 and below with the Android driver it would fail with a syntax error. Use the bundled driver there, or keep a manual fallback.
- **"Duplicates are a data error."** Let the new exception surface, and catch it where you can report it. For batch syncs, decide whether one bad row should fail the page (the new default) or be skipped. If it should be skipped, upsert row by row inside your own `withWriteTransaction` and catch per row, or filter duplicates out before writing. The row-by-row version is below.
- **"Skip anything that conflicts."** That is `@Insert(onConflict = OnConflictStrategy.IGNORE)`, not `@Upsert`. Remember that it also ignores primary-key conflicts.

Here is the row-by-row version. It uses the same `User` entity and DAO, and needs one more import, `androidx.room3.withWriteTransaction`:

```kotlin
suspend fun upsertSkippingDuplicates(db: AppDatabase, users: List<User>): List<User> {
    val rejected = mutableListOf<User>()
    db.withWriteTransaction {
        for (user in users) {
            try {
                db.userDao().upsert(user)
            } catch (e: SQLiteException) {
                rejected += user
            }
        }
    }
    return rejected
}
```

I ran it on 3.1.0-rc01 with the bundled driver. Row 4 (`bob@example.com`) already existed, and I passed Cy (5), Bobby (6, `bob@example.com`) and Di (7). It returned `[User(id=6, ...)]`, and Cy and Di were committed. Under SQLite's default ABORT resolution, a constraint error backs out only the current statement, so the outer transaction stays usable. I didn't check this with `AndroidSQLiteDriver`. In real code, also check that the exception really is a constraint error (code 2067) before you swallow it. Otherwise a full disk would be counted as a "duplicate".

Tests also need a look. A test that passes on a JVM with `BundledSQLiteDriver` uses the native path. If production uses `AndroidSQLiteDriver` on older devices, it doesn't.

## Also in 3.1.0-rc01

Two smaller items are in the same release. Auto-migrations that add an index now create the index directly instead of recreating the table. And there is a new `OpenFailureHandler`, set with `RoomDatabase.Builder.setOpenFailureHandler`. It is called when the first open or configuration of the database fails and built-in recovery didn't help. If the handler returns normally, Room retries once. If it rethrows, the open fails.

## Takeaways

1. Room 3.1.0-rc01 compiles `@Upsert` to `INSERT ... ON CONFLICT (<primary key>) DO UPDATE` (or `DO NOTHING` plus `changes()` for row-ID returns) when the SQLite engine is 3.24.0 or newer.
2. Because the conflict target is the primary key, conflicts on any other `UNIQUE` index now throw `SQLiteException`. Before, they were silently ignored, or returned `-1` from row-ID upserts. Inside a list upsert, that exception rolls back the whole call.
3. The path is chosen per device from `sqlite_version()`. The bundled driver always takes the native path; the Android driver takes it on API 30+ and keeps the old behavior below.
4. Find upserts on tables with secondary unique keys, decide what a duplicate means, and use an explicit `ON CONFLICT (column)` query, a catch, or `@Insert(IGNORE)` to say so.

## References

- AndroidX Room 3 release notes (3.1.0-rc01, December 18, 2026): https://developer.android.com/jetpack/androidx/releases/room3
- AndroidX SQLite release notes (2.8.0-rc01): https://developer.android.com/jetpack/androidx/releases/sqlite
- AndroidX Room 2.x release notes: https://developer.android.com/jetpack/androidx/releases/room
- Commit `ea5fd98`, "Optimize @Upsert DAO functions to use native INSERT ON CONFLICT": https://android.googlesource.com/platform/frameworks/support/+/ea5fd98c74471c82ef90582e540c56b2fa055e00
- Commit `c366e94`, "Optimize row-ID-returning @Upsert DAO functions on SQLite 3.24+": https://android.googlesource.com/platform/frameworks/support/+/c366e948bcd44688d6cb87d9dd0e22abe5bf1c31
- `EntityUpsertAdapter.kt` at `c366e94`: https://android.googlesource.com/platform/frameworks/support/+/c366e948bcd44688d6cb87d9dd0e22abe5bf1c31/room3/room3-runtime/src/commonMain/kotlin/androidx/room3/EntityUpsertAdapter.kt
- `EntityUpsertAdapterWriter.kt` at `c366e94`: https://android.googlesource.com/platform/frameworks/support/+/c366e948bcd44688d6cb87d9dd0e22abe5bf1c31/room3/room3-compiler/src/main/kotlin/androidx/room3/writer/EntityUpsertAdapterWriter.kt
- SQLite, "UPSERT": https://sqlite.org/lang_upsert.html
- SQLite, "ON CONFLICT clause" (the default ABORT resolution): https://sqlite.org/lang_conflict.html
- SQLite, core functions (`changes()`, `last_insert_rowid()`): https://sqlite.org/lang_corefunc.html
- Android, `android.database.sqlite` package summary (SQLite version per API level): https://developer.android.com/reference/android/database/sqlite/package-summary
