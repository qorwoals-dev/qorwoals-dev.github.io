---
title: "Room 3.1의 손상 복구: allowDataLossOnRecovery, OpenFailureHandler, 그리고 그보다 먼저 파일을 지워 버리는 Android 드라이버"
tags: [android, room, sqlite, jetpack]
english_post: /blog/room3-3-1-corruption-recovery-openfailurehandler/
---

실제 폰에서도 데이터베이스 파일은 읽을 수 없게 될 수 있다. 저장 장치 오류, 잘못된 백업 복원, 손으로 복사해 넣은 파일 같은 경우다. 그다음 앱이 어떻게 동작할지는 대개 내가 고른 적 없는 라이브러리 기본값이 정한다. 현재 RC 단계인 Room 3.1은 바로 이 순간을 위한 빌더 옵션 두 개를 추가했다. `allowDataLossOnRecovery()`와 `setOpenFailureHandler()`다. 작은 프로젝트를 만들어 데이터베이스 파일을 일부러 망가뜨리고, 실제로 어떤 코드가 실행되는지 지켜봤다.

결론부터 말하면, `BundledSQLiteDriver`에서는 두 옵션이 문서대로 동작한다. 기본 Android 드라이버에서는 Room의 새 옵션이 쓰이기도 전에 Android 프레임워크가 손상된 파일을 지워 버린다. 데이터 손실에 동의(opt in)했든 안 했든 마찬가지다. 이 글의 나머지에서는 어떻게 이 결론에 이르렀는지, 그리고 앱에서는 무엇을 바꾸면 좋을지 다룬다.

## 배경: 이 API들은 어디서 왔나

Room 3는 Room의 Kotlin Multiplatform 후속작으로, 새 패키지이자 Maven 그룹인 `androidx.room3`로 배포된다. 이 블로그의 이전 글에서 `@Upsert` 변경을 다룬 적이 있다. stable 라인은 3.0.3이다. 3.1.0-rc01은 2026년 12월 18일에 `androidx.sqlite` 2.8.0-rc01과 함께 나왔다. Google Maven의 아티팩트에도 같은 날짜가 찍혀 있다. `room3-runtime-android-3.1.0-rc01.aar`의 `Last-Modified`는 `Fri, 18 Dec 2026 17:01:16 GMT`이다.

두 API는 3.1의 서로 다른 프리릴리스에서 들어왔다.

- 3.1.0-alpha03 (2026년 10월 21일): "Added `allowDataLossOnRecovery()` to `RoomDatabase.Builder` to allow recovering from database opening and corruption failures."
- 3.1.0-rc01 (2026년 12월 18일): "Added `OpenFailureHandler` and `RoomDatabase.Builder.setOpenFailureHandler` to handle initial database open and configuration failures."

RC에서 API가 추가되는 일은 드물다. 그러니 3.1.0 정식 버전 전까지 세부 사항은 바뀔 수 있다고 보는 게 맞다. rc01 소스 jar를 오늘자 `androidx-main`과 비교해 봤는데, 이 글에서 다루는 파일(`RoomConnectionManager.kt`, `OpenFailureHandler.kt`, 그리고 `sqlite-framework`의 `AndroidSQLiteDriver.android.kt`)에는 차이가 없었다.

## 3.1에서 Room이 데이터베이스를 여는 과정

아래 과정은 `RoomDatabase` 인스턴스마다 한 번, 첫 연결을 열 때 일어난다. Room은 지연해서 열기 때문에 이 과정은 `build()`가 아니라 첫 DAO 호출에서 실행된다. 로직은 `BaseRoomConnectionManager`(모든 플랫폼이 공유하는 공통 코드)에서 읽었다.

1. **열고 검증한다.** Room은 `driver.open(fileName)`을 호출하고 곧바로 `PRAGMA schema_version`을 실행한다. 소스 주석에 따르면 이 쿼리는 "just for checking corruptions"다.
2. **한 번 재시도한다.** 실패하면 500 ms를 기다렸다가 다시 시도한다.
3. **허용된 경우 삭제한다.** 두 번째 시도도 실패하면, 다음 세 조건을 모두 만족할 때만 파일을 지운다. 오류가 `androidx.sqlite.SQLiteException`이고, 데이터베이스가 `:memory:`가 아니고, `allowDataLossOnRecovery`가 켜져 있어야 한다. 그러면 `notes.db`, `-wal`, `-shm`, `-journal`을 지우고 마지막으로 한 번 더 연다. 조건이 맞지 않으면 오류를 다시 던진다.
4. **설정한다.** 새 연결에 journal mode, `synchronous`, busy timeout을 설정하고, 테이블을 만들거나 마이그레이션을 실행한 뒤 `onOpen`을 호출한다. 마이그레이션이 빠져 있으면 여기서 `IllegalStateException`으로 실패한다.
5. **핸들러에게 묻는다.** 1–4단계는 `retryOnOpenFailure`로 감싸져 있다. 여기서 `CancellationException`이 아닌 `Exception`이 나오고 `OpenFailureHandler`가 설정되어 있으면 `onOpenFailure(exception)`을 호출한다. 핸들러가 정상적으로 반환하면 1–4단계를 한 번 더 실행한다. 핸들러가 예외를 던지면 그 예외가 호출한 쪽으로 전달된다.

`setOpenFailureHandler`의 KDoc도 같은 순서를 설명한다. 손상된 파일은 데이터 손실 복구가 먼저, 그다음은 destructive migration fallback, 마지막이 내 핸들러다. `OpenFailureHandler`는 `suspend fun onOpenFailure(exception: Exception)` 하나만 가진 `fun interface`다. KDoc에는 규칙이 네 개 더 있다. 핸들러를 부르기 전에 열려 있던 연결은 롤백하고 닫는다. 핸들러가 도는 동안 다른 데이터베이스 작업은 기다린다. 핸들러 안에서 `RoomDatabase`를 건드리면 안 된다. 그리고 커넥션 풀 타임아웃(기본 30초, `setConnectionPoolTimeout` 참고)보다 오래 걸리는 핸들러는 "may be cancelled and restarted"이다. 그래도 데이터베이스가 열리지 않으면, 다음 데이터베이스 작업이 "starts over and calls `onOpenFailure` on failure"이다.

코드에서 두 가지가 따라 나온다. 첫째, 이 장치는 **여는 순간**만 다룬다. `PRAGMA schema_version`을 통과한 뒤 쿼리가 손상된 페이지를 만나면, 그건 그냥 그 쿼리의 예외일 뿐이다. 둘째, 1단계가 오류를 보려면 **드라이버**가 그 오류를 위로 올려 줘야 한다. 바로 이 두 번째 지점에서 Android가 다르다.

## Android 드라이버는 손상을 스스로 처리한다

Android에서 `setDriver`를 호출하지 않으면 Room 빌더는 `AndroidSQLiteDriver`를 쓴다(`build()` 소스 주석: "No driver, use default one for Android"). `sqlite-framework` 2.8.0-rc01에서 이 드라이버의 `open`은 두 줄이다.

```kotlin
override fun open(fileName: String): SQLiteConnection {
    val database = SQLiteDatabase.openOrCreateDatabase(fileName, null)
    return SupportSQLiteConnection(FrameworkSQLiteDatabase(database))
}
```

이 두 인자 오버로드는 경로와 `CursorFactory`(여기서는 `null`)를 받는다. 프레임워크 소스를 보면 이 오버로드는 `openDatabase(path, factory, CREATE_IF_NECESSARY, null)`을 호출한다. 즉 `DatabaseErrorHandler`가 전달되지 않고, `SQLiteDatabase` 생성자가 그 자리에 `new DefaultDatabaseErrorHandler()`를 넣는다. 프레임워크 레퍼런스도 같은 규칙을 적어 두었다. 핸들러로 null을 넘기면 "this class is used as the default"이다. 다만 레퍼런스 페이지에는 이 클래스가 무엇을 하는지는 나와 있지 않다. AOSP 소스에는 있다. `onCorruption`은 데이터베이스가 아직 열리지 않았으면 데이터베이스 파일을 지운다. 이미 열려 있으면 데이터베이스를 닫고 파일(또는 attach된 데이터베이스들의 파일)을 지운다. 그리고 `SQLiteDatabase.open()`은 손상 오류를 잡으면 `onCorruption()`을 호출하고 다시 연다.

그래서 기본 드라이버에서는 Room의 1단계가 오류를 보기도 전에 손상된 파일이 이미 사라져 있는 경우가 많다. 실험으로 확인해 보자.

## 코드: 실험

버전: room3 3.1.0-rc01 + KSP 2.3.16, `androidx.sqlite` 2.8.0-rc01, AGP 9.5.3(built-in Kotlin), Gradle 9.9.4, Kotlin Gradle plugin 2.5.0(루트 프로젝트에 `kotlin("jvm") version "2.5.0"`을 선언했고, AGP의 built-in Kotlin도 같은 플러그인으로 resolve되었다), compileSdk 37.2, API 24와 API 37의 Robolectric 4.18.1, OpenJDK 21. 프로젝트는 모듈 두 개로 되어 있다. `:app`은 기본 드라이버를 쓰는 Android 앱으로, Robolectric으로 테스트한다. `:jvm`은 `BundledSQLiteDriver`를 쓰는 평범한 Kotlin/JVM 프로그램이다. 아래 공유 소스 파일 세 개는 두 모듈에 바이트 단위로 똑같이 복사되어 있다.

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

데이터베이스에는 마이그레이션 없이 버전만 2로 올린 쌍둥이가 있다. 손상이 아닌 실패를 일으키기 위해서다.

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

앱에 남겨 둘 만하다고 생각하는 부분은 핸들러다. 이 핸들러는 SQLite 수준의 오류에만 반응한다. 망가진 파일을 지우지 않고 옆으로 옮겨 두기 때문에 나중에 살펴볼 수 있고, 그다음 Room이 새 파일로 재시도하게 둔다. 마이그레이션 누락은 앱의 버그이지 데이터를 버려서 고칠 일이 아니므로 그대로 다시 던진다.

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

파일을 망가뜨리는 방법은 두 가지다. 첫 페이지(`SQLite format 3` 헤더가 있는 곳)를 덮어쓰거나, 헤더는 그대로 두고 중간 페이지 하나를 덮어쓴다.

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

### BundledSQLiteDriver에서 (JVM)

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

`gradle :jvm:run` 출력(격리 폴더 이름은 타임스탬프라서 실행할 때마다 달라진다):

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

소스와 일치한다. A: 기본값은 500 ms 재시도 후 요란하게 실패하고 파일은 그대로 둔다. B: 플래그를 켜면 Room이 파일을 지우고 빈 데이터베이스를 새로 만든다. C: 플래그 없이도 핸들러가 `SQLITE_NOTADB`(26)를 받아 파일을 옮기고, Room의 재시도가 성공한다. D: 헤더가 멀쩡하니 열기는 성공하고, 두 옵션 모두 실행되지 않는다. 손상된 페이지에 닿는 쿼리는 매번 `SQLITE_CORRUPT`(11)로 실패하고, 파일은 그대로 남는다.

### 기본 Android 드라이버에서 (Robolectric)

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

`gradle clean :app:testDebugUnitTest :app:assembleDebug :jvm:run`은 통과했다. 테스트 실행 6회(테스트 3개 × API 24와 37), 실패 0회다. 아래는 API 37 실행에서 관련 있는 줄만 뽑은 것이다(임시 경로는 `<tmp>`로 줄였고, `DB wipe detected` 줄은 뺐다).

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

JVM 결과와 비교하면 이렇다.

- **헤더 손상:** 예외도 없고, 핸들러 호출도 없고, 데이터베이스는 비어 있다. `allowDataLossOnRecovery()`를 켜지 않았는데도 그렇다. 프레임워크의 핸들러가 `openOrCreateDatabase` 안에서 파일을 지웠기 때문에, Room은 멀쩡한 빈 파일을 받았다.
- **페이지 손상:** 첫 쿼리가 `SQLiteDatabaseCorruptException`을 던지고, 그 과정에서 프레임워크가 파일을 지운다. 같은 `RoomDatabase` 인스턴스는 이후 모든 호출에서 "connection is closed"로 실패한다. 프레임워크 핸들러가 데이터베이스를 닫았기 때문이다(소스에 "will cause subsequent operations to fail"이라고 적혀 있다). 다음 인스턴스는 빈 파일에서 시작한다. bundled 드라이버에서는 같은 손상이 파일을 그대로 두고 쿼리만 실패시켰다.
- **마이그레이션 누락:** 핸들러는 두 드라이버에서 똑같이 동작한다. `IllegalStateException`("A migration from 1 to 2 was required but not found…")을 받아 다시 던졌고, KDoc 설명대로 다음 DAO 호출에서 다시 불렸다.

## 트레이드오프와 언제 무엇을 쓸까

아래는 위 실행 결과를 바탕으로 한 내 의견이다.

- **기본 Android 드라이버를 계속 쓴다면,** `allowDataLossOnRecovery()`나 손상 대응용 `OpenFailureHandler`가 바꾸는 건 거의 없다. 프레임워크의 손상 핸들러가 먼저 처리하기 때문이다. 손상은 곧 조용한 데이터 손실이라고 가정하고 대비하자. 중요한 데이터는 서버와 동기화하거나, 복원할 수 있는 곳에 백업해 두자. 그래도 핸들러는 손상이 아닌 실패, 예를 들어 마이그레이션 누락이나 `Callback`에서 던진 예외에는 여전히 쓸모가 있다.
- **`BundledSQLiteDriver`를 쓴다면**([SQLite KMP 페이지](https://developer.android.com/kotlin/multiplatform/sqlite)가 권장하는 드라이버), 이제 기본값은 안전하지만 엄격하다. 파일이 손상되면 매번 첫 데이터베이스 호출이 0.5초쯤 뒤에 실패하고, 손을 쓰기 전까지 앱은 망가진 채로 남는다. 두 옵션 중 하나를 고르자. 플래그는 한 줄이면 된다. `QuarantineOnOpenFailure` 같은 핸들러는 증거를 남기고 보고까지 할 수 있다. 다만 bundled 드라이버를 Android 기기나 Robolectric에서는 실행해 보지 않았다(Android 아티팩트에는 기기용 `.so` 파일만 들어 있다). JVM 결과는 같은 Room 공통 코드를 반영하지만, 이건 측정이 아니라 추론이다.
- **열린 뒤에 발견되는 손상은 어느 옵션도 다루지 않는다.** 중간 페이지가 망가진 파일은 두 드라이버 모두에서 `PRAGMA schema_version` 검사를 통과했다. 이런 손상을 잡고 싶다면 `PRAGMA quick_check` 같은 것을 직접 돌려야 한다. 큰 데이터베이스에서 그 비용이 얼마인지는 측정하지 않았다.
- **핸들러는 빠르고 부작용이 안전하게 짜자.** 다른 작업이 모두 핸들러를 기다리고, 커넥션 풀 타임아웃보다 오래 걸리면 취소되고 다시 시작될 수 있다. 파일 이름 바꾸기 정도는 괜찮다. 핸들러 안에서 손상된 파일을 업로드하는 건 안 된다. 그런 작업은 큐에 넣자.
- **아직 RC다.** 핸들러 API는 rc01에서 나왔으니, 정확한 동작에 기대기 전에 3.1.0 stable 릴리스 노트를 확인하자.

내 환경의 한계도 하나 있다. Robolectric은 실제 프레임워크의 `SQLiteDatabase`와 `DefaultDatabaseErrorHandler` Java 코드를 호스트용으로 빌드한 SQLite와 함께 실행한다. 기기와 가깝지만 기기는 아니다. 폰이나 에뮬레이터에서는 테스트하지 않았다.

## 정리

- Room 3.1.0-rc01(2026년 12월 18일)은 `allowDataLossOnRecovery()`(alpha03부터)와 `setOpenFailureHandler()`(rc01)를 추가한다. 둘 다 첫 연결을 열고 설정하는 동안에만 동작한다.
- Room의 순서는 이렇다. `PRAGMA schema_version`으로 검증하고, 500 ms 뒤 재시도하고, 플래그가 켜져 있고 오류가 `SQLiteException`이면 파일을 지우고, 마이그레이션을 실행한 다음, 핸들러를 부르고 한 번 더 시도한다.
- 기본 `AndroidSQLiteDriver`는 프레임워크의 `DefaultDatabaseErrorHandler`로 데이터베이스를 열고, 이 핸들러는 손상된 파일을 스스로 지운다. 그래서 헤더 손상은 예외 없이 빈 데이터베이스가 되고, 나중에 발견된 손상은 `RoomDatabase` 인스턴스를 망가뜨리고 파일을 지운다.
- `BundledSQLiteDriver`에서는 opt in하지 않는 한 아무것도 지워지지 않는다. 플래그를 쓰거나, 파일을 격리하고 `SQLiteException`이 아닌 것은 다시 던지는 핸들러를 쓰자.

## 참고 자료

- Room3 릴리스 노트 (3.1.0-rc01, 3.1.0-alpha03 항목): https://developer.android.com/jetpack/androidx/releases/room3
- `OpenFailureHandler` 레퍼런스: https://developer.android.com/reference/kotlin/androidx/room3/OpenFailureHandler
- `RoomDatabase.Builder` 레퍼런스 (`allowDataLossOnRecovery`, `setOpenFailureHandler`): https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.Builder
- Room의 열기/복구 로직, `RoomConnectionManager.kt`: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/room3/room3-runtime/src/commonMain/kotlin/androidx/room3/RoomConnectionManager.kt
- `AndroidSQLiteDriver` 소스: https://android.googlesource.com/platform/frameworks/support/+/refs/heads/androidx-main/sqlite/sqlite-framework/src/androidMain/kotlin/androidx/sqlite/driver/AndroidSQLiteDriver.android.kt
- `DefaultDatabaseErrorHandler` 레퍼런스: https://developer.android.com/reference/android/database/DefaultDatabaseErrorHandler
- `DefaultDatabaseErrorHandler` 소스: https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/database/DefaultDatabaseErrorHandler.java
- `SQLiteDatabase` 소스 (`open()`과 손상 처리): https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/database/sqlite/SQLiteDatabase.java
- Kotlin Multiplatform용 SQLite 드라이버: https://developer.android.com/kotlin/multiplatform/sqlite
