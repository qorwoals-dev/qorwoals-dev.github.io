---
title: "Room 3.1의 @Upsert가 네이티브 ON CONFLICT로 바뀌었다: 빨라진 upsert, 그리고 이제 예외를 던지는 UNIQUE 충돌"
tags: [android, room, sqlite, kotlin]
english_post: /blog/room3-upsert-native-on-conflict-unique-index/
---

2026년 12월 18일 `androidx.room3:room3-*:3.1.0-rc01`이 나왔다. 릴리스 노트는 대부분 버그 수정이지만, 앱 코드에서 바로 드러나는 동작 변경이 하나 있다. 이제 `@Upsert` DAO 함수는 데이터베이스 엔진이 SQLite 3.24.0 이상이면 SQLite 자체의 `INSERT ... ON CONFLICT` 문을 실행한다. 이전에는 일단 insert를 시도하고, 예외가 나면 잡아서 update하는 폴백 방식이었다. 릴리스 노트에는 이런 문장이 붙어 있다. "SQLite 3.24.0 이상에서는 새 기본 키를 가진 `@Upsert`가 보조 `UNIQUE` 인덱스에서 충돌하면, 무시되거나 -1을 반환하는 대신 `SQLiteException`을 던진다."

기본 키가 아닌 unique 컬럼이 있는 테이블이라면 이 문장이 중요하다. 이메일, 외부 ID, slug 같은 컬럼이 그 예다. 지금까지 조용히 사라지던 쓰기 중 일부가 이제 예외를 던진다. 그리고 네이티브 경로는 SQLite 엔진이 충분히 새로울 때만 쓰이기 때문에, 같은 Room 버전이라도 기기에 따라 두 가지로 동작할 수 있다.

이 글에서는 동작이 왜 바뀌었는지 설명하고, JVM에서 도는 작은 프로그램으로 변경 전후를 비교한 다음, DAO에서 무엇을 해야 하는지 정리한다.

## 버전과 실행한 것

| 항목 | 버전 |
|---|---|
| Room 3 | `androidx.room3:room3-runtime` / `room3-compiler` **3.1.0-rc01** (**3.1.0-alpha04**와 비교) |
| SQLite 드라이버 | `androidx.sqlite:sqlite-bundled` 2.8.0-rc01 (alpha 실행에는 2.8.0-alpha04). `sqlite_version()` 결과는 3.53.4 |
| Kotlin / KSP | Kotlin Gradle 플러그인 2.5.0, KSP 2.3.16 |
| 빌드 / JDK | Gradle 8.14.3, OpenJDK 21.0.13 |
| 읽은 소스 | AndroidX 커밋 `ea5fd98`(2026년 11월 16일), `c366e94`(2026년 11월 18일) |

아래 내용은 모두 JVM에서 `BundledSQLiteDriver`로 실행했다. Android 기기나 에뮬레이터에서는 돌리지 않았다. Android에만 해당하는 설명은 Room 소스와 Android 문서를 근거로 했고, 그런 부분은 따로 밝혀 두었다.

이 변경은 **Room 3**(`androidx.room3`)에만 들어갔다. Room 2.x 릴리스 노트(최신 안정 버전 2.8.5)에는 관련 내용이 없다.

## 배경: 기존 @Upsert의 동작 방식

`@Upsert`는 "이 엔티티를 insert하고, 이미 있으면 update하라"는 뜻이다. 이번 릴리스 전까지 Room의 런타임 클래스 `EntityUpsertAdapter`는 이걸 두 단계로 처리했다.

1. 평범한 `INSERT INTO users (...) VALUES (...)`를 실행한다.
2. `SQLiteException`이 나면 그게 유일성(uniqueness) 오류인지 확인한다. 코드 `2067`(`SQLITE_CONSTRAINT_UNIQUE`)이나 `1555`(`SQLITE_CONSTRAINT_PRIMARYKEY`), 또는 메시지에 "unique"라는 단어가 있는지를 본다. 유일성 오류라면 `UPDATE users SET ... WHERE id = ?`를 실행한다.

2단계는 *어느* unique 제약이 실패했는지 모른다. `id = 1`인 행에 이미 `email = ada@example.com`이 있는 상태에서 `User(id = 2, email = "ada@example.com")`를 upsert한다고 해 보자. insert는 이메일 인덱스에서 실패한다. 그러면 폴백이 `UPDATE ... WHERE id = 2`를 실행하는데, 일치하는 행이 없으니 아무 일도 없이 정상 반환된다. 아무것도 쓰이지 않았는데 오류도 나지 않는다. 행 ID를 반환하는 upsert라면 결과는 `-1`이었다. 이건 Room이 실제 update에 반환하는 값과 같다. 그래서 호출하는 쪽은 "update됐다"와 "버려졌다"를 구별할 수 없었다.

이 폴백은 느리기도 하다. 충돌이 날 때마다 예외를 던지고 잡고, 문장 하나를 롤백한다.

## 3.1.0-rc01이 대신 하는 일

AndroidX 커밋 두 개가 이 변경을 담고 있다. 둘 다 버그 `b/578438482`에 연결되어 있다.

**커밋 `ea5fd98`, `Unit`을 반환하는 함수용.** 이제 Room 컴파일러는 upsert 가능한 엔티티마다 SQL 문자열 두 개를 더 생성해서 `EntityUpsertAdapter`에 넘긴다. 아래는 내 테스트 엔티티에 대해 KSP가 생성한 `UserDao_Impl.kt`에서 가져온 것이다.

```text
INSERT INTO `users` (`id`,`email`,`name`) VALUES (?,?,?)
  ON CONFLICT (`id`) DO UPDATE SET `email` = excluded.`email`,`name` = excluded.`name`

INSERT INTO `users` (`id`,`email`,`name`) VALUES (?,?,?)
  ON CONFLICT (`id`) DO NOTHING
```

**충돌 대상(conflict target)은 항상 기본 키다.** `EntityUpsertAdapterWriter`는 `entity.primaryKey.columnNames`로 대상을 만들고, `SET` 목록에는 기본 키가 아닌 모든 컬럼을 넣는다. FTS 테이블 같은 가상 테이블과 기본 키 컬럼이 없는 엔티티는 두 문자열 모두 `null`을 받아 기존 폴백을 그대로 쓴다. 모든 컬럼이 기본 키인 엔티티는 update할 게 없으니 두 문자열 모두 `DO NOTHING` 형태가 된다.

런타임에서 어댑터는 어느 경로를 쓸지 한 번만 정한다. 첫 upsert 때 `SELECT sqlite_version()`을 실행하고, 그 결과를 `SQLiteVersion(3, 24, 0)`과 비교해 필드에 캐시한다. SQLite는 3.24.0(2018-06-04)에서 UPSERT 문법을 추가했다.

**커밋 `c366e94`, 행 ID를 반환하는 함수용**(`Long`, `List<Long>`, `LongArray` 등). 이 함수들은 `DO UPDATE`를 쓸 수 없다. Room은 어댑터의 KDoc에서 그 이유를 설명한다. SQLite는 insert든 update든 `changes() == 1`을 보고하고, update일 때는 `last_insert_rowid()`를 바꾸지 않는다. 그래서 네이티브 경로는 `DO NOTHING` 문을 실행한 뒤 `SELECT changes(), last_insert_rowid()`를 실행한다. 한 행이 바뀌었으면 새 행 ID를 반환한다. 바뀐 행이 없으면 기본 키 충돌이 있었다는 뜻이므로, Room은 생성된 `UPDATE`를 실행하고 `-1`을 반환한다. 기존 반환값 규칙은 그대로 유지된다.

**보조 인덱스 충돌이 이제 예외를 던지는 이유.** Room이 그렇게 하기로 한 게 아니다. SQLite가 UPSERT를 그렇게 정의한다. SQLite 문서에 따르면 insert가 "충돌 대상 유일성 제약을 실패시킬" 경우에 `DO NOTHING`이나 `DO UPDATE`가 대신 실행된다. 다른 제약 실패는 평소처럼 처리되고, 기본값은 문장 중단(abort)이다. Room의 충돌 대상은 기본 키다. `email` 충돌은 그 제약이 아니므로 SQLite가 `SQLITE_CONSTRAINT_UNIQUE`를 내고, Room은 그 오류를 그대로 전달한다.

커밋 메시지에는 변경 이유가 하나 더 있다. 속도다. 아래 수치는 작성자가 로컬 Pixel 10에서 측정해 보고한 값이다. 공개된 벤치마크 스위트의 결과가 아니고, 나는 재현해 보지 않았다.

- 반환값 없는 upsert로 *기존* 행 100개 처리: 8–11 ms에서 약 0.5 ms로(1회 실행, Android 드라이버와 번들 드라이버)
- WAL 모드에서 충돌하는 행 250개를 행 ID 반환 upsert로 처리: `BundledSQLiteDriver`에서 21.91 → 3.96 ms, `AndroidSQLiteDriver`에서 22.99 → 6.74 ms
- *새* 행 upsert: Android 드라이버에서 19–30% 빨라졌고, 번들 드라이버에서는 거의 같았다(그 실행에서는 2–8% 느림)

## 직접 확인하기: 프로그램 하나, Room 버전 둘

빌드 파일은 Room 버전을 Gradle 프로퍼티로 받는다. 그래서 같은 코드를 두 릴리스에 대해 돌릴 수 있다.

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

`settings.gradle.kts`에는 `google()`과 `mavenCentral()`만 선언했다(플러그인용으로 `gradlePluginPortal()` 추가). 프로그램에는 unique `email` 인덱스가 있는 엔티티가 하나 있다.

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

`gradle run -Proom=3.1.0-alpha04 -Psqlite=2.8.0-alpha04`의 출력:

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

`gradle run`(3.1.0-rc01)의 출력:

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

두 실행 결과가 보여 주는 것은 이렇다.

- **1, 2, 5, 6번은 두 버전에서 똑같다.** 평범한 insert와 기본 키 update는 예전과 같고, 행 ID upsert는 여전히 update에 `-1`을 반환한다.
- **3, 4번은 예전에는 조용히 실패했다.** alpha04에서 Mallory와 Eve는 기록되지 않았는데도 호출은 "성공"했다. 4번은 6번의 진짜 update와 똑같이 `-1`을 반환했다. rc01에서는 둘 다 `UNIQUE constraint failed: users.email`을 던진다.
- **7번이 가장 놀라기 쉬운 경우다.** 생성된 `upsertAll`은 트랜잭션 하나 안에서 실행된다. `performSuspending(__db, false, true)`이고, 마지막 인자가 `inTransaction`이다. alpha04에서는 Bobby(id 6)만 버려지고 Cy와 Di는 커밋됐다. rc01에서는 예외가 배치 전체를 롤백해서 Cy도 Di도 테이블에 없다. 서버에서 받은 페이지를 `upsertAll`로 동기화하고 있다면, 이제 중복 이메일 하나 때문에 한 행이 아니라 페이지 전체를 잃는다.
- **8번은 두 버전 모두 동작한다.** Room의 쿼리 파서는 `@Query` 안의 upsert 절을 받아 준다. 그러니 이메일이 진짜 식별자라면 그렇다고 코드에 명시할 수 있다.

## 기기가 중요하다: 같은 Room, 다른 두 동작

네이티브 경로를 쓸지는 Room 버전이 아니라 SQLite *엔진*에 달렸다.

- `BundledSQLiteDriver`를 쓰면 Room이 자체 SQLite를 함께 배포한다(2.8.0-rc01에서는 3.53.4). 그래서 항상 네이티브 경로를 탄다.
- `AndroidSQLiteDriver`를 쓰면 플랫폼의 SQLite를 쓴다. Android `android.database.sqlite` 문서는 API 28에 SQLite 3.22, API 30에 3.28을 적어 두었다. API 29는 표에 없고, 문서에 따르면 표에 없는 릴리스는 바로 아래 버전의 SQLite를 쓴다. 따라서 API 29 이하는 기존 폴백을, API 30 이상은 새 경로를 타게 된다. 릴리스 노트의 "Android API 30+ 등"이라는 표현과도 맞는다. 같은 페이지는 일부 기기 제조사가 다른 SQLite 버전을 탑재한다는 경고도 한다. Room이 API 레벨이 아니라 런타임에 `sqlite_version()`을 확인하는 이유가 이것이다.

그러니 `minSdk`가 30 미만이고 Android 드라이버를 쓴다면, 같은 APK가 어떤 폰에서는 중복 이메일 upsert를 조용히 버리고 다른 폰에서는 예외를 던질 수 있다. Android 드라이버는 기기에서 테스트하지 못했으므로, 이 부분은 실행 결과가 아니라 소스와 문서를 읽고 내린 결론이다.

Android에서 `androidx.sqlite.SQLiteException`은 `android.database.SQLException`의 타입 별칭이다. `SQLiteConstraintException` 같은 플랫폼 제약 오류는 그 하위 클래스이므로, 공통 코드의 `catch (e: SQLiteException)`은 두 드라이버 모두에서 새 오류를 잡는다.

## DAO에서 해야 할 일

먼저 영향이 있는지 확인한다. 기본 키가 아닌 컬럼에 `unique = true` 인덱스가 있거나, 마이그레이션에서 `UNIQUE` 컬럼을 만든 엔티티를 찾고, 그 엔티티에 붙은 `@Upsert`를 모두 찾는다. 하나도 없다면 이번 변경은 공짜로 얻는 속도 향상이다.

있다면 충돌이 *무엇을 뜻해야 하는지* 정하고, 그걸 코드에 적어 둔다. 어느 버전의 기본 동작에도 기대지 말자.

- **"자연 키가 곧 식별자다."** 8번처럼 그 키로 명시적으로 upsert한다. `@Query`에 `INSERT ... ON CONFLICT (email) DO UPDATE SET ...`를 쓰면 된다. 이 문법은 SQLite 3.24 이상이 필요하므로, API 29 이하에서 Android 드라이버로 돌리면 구문 오류가 난다. 그런 환경에서는 번들 드라이버를 쓰거나 수동 폴백을 남겨 둔다.
- **"중복은 데이터 오류다."** 새 예외가 올라오게 두고, 보고할 수 있는 곳에서 잡는다. 배치 동기화라면 잘못된 행 하나가 페이지 전체를 실패시킬지(새 기본 동작), 아니면 그 행만 건너뛸지 정해야 한다. 건너뛰려면 직접 연 `withWriteTransaction` 안에서 행 단위로 upsert하며 행마다 예외를 잡거나, 쓰기 전에 중복을 걸러 낸다. 행 단위 방식은 아래에 있다.
- **"충돌하는 건 전부 건너뛴다."** 그건 `@Upsert`가 아니라 `@Insert(onConflict = OnConflictStrategy.IGNORE)`다. 이 방식은 기본 키 충돌도 무시한다는 점을 기억하자.

행 단위 방식은 이렇다. 같은 `User` 엔티티와 DAO를 쓰고, import가 하나 더 필요하다(`androidx.room3.withWriteTransaction`).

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

3.1.0-rc01과 번들 드라이버로 돌려 봤다. 행 4(`bob@example.com`)가 이미 있는 상태에서 Cy(5), Bobby(6, `bob@example.com`), Di(7)를 넘겼다. 결과는 `[User(id=6, ...)]`였고, Cy와 Di는 커밋됐다. SQLite의 기본 ABORT 해결 방식에서는 제약 오류가 현재 문장만 되돌리므로, 바깥 트랜잭션은 계속 쓸 수 있다. `AndroidSQLiteDriver`로는 확인하지 않았다. 실제 코드에서는 예외를 삼키기 전에 그게 정말 제약 오류(코드 2067)인지도 확인해야 한다. 그렇지 않으면 디스크가 가득 찬 상황도 "중복"으로 처리된다.

테스트도 다시 봐야 한다. JVM에서 `BundledSQLiteDriver`로 통과하는 테스트는 네이티브 경로를 탄다. 프로덕션이 오래된 기기에서 `AndroidSQLiteDriver`를 쓴다면 그쪽은 네이티브 경로를 타지 않는다.

## 3.1.0-rc01의 다른 변경

같은 릴리스에 작은 변경이 두 가지 더 있다. 인덱스를 추가하는 자동 마이그레이션이 이제 테이블을 다시 만들지 않고 인덱스를 바로 생성한다. 그리고 새 `OpenFailureHandler`가 추가됐다. `RoomDatabase.Builder.setOpenFailureHandler`로 설정하며, 데이터베이스를 처음 열거나 설정하다가 실패했고 내장 복구로도 해결되지 않았을 때 호출된다. 핸들러가 정상 반환하면 Room이 한 번 다시 시도하고, 예외를 다시 던지면 열기가 실패한다.

## 정리

1. Room 3.1.0-rc01은 SQLite 엔진이 3.24.0 이상이면 `@Upsert`를 `INSERT ... ON CONFLICT (<기본 키>) DO UPDATE`로 컴파일한다. 행 ID를 반환하는 경우에는 `DO NOTHING`과 `changes()`를 쓴다.
2. 충돌 대상이 기본 키이므로, 다른 `UNIQUE` 인덱스에서 나는 충돌은 이제 `SQLiteException`을 던진다. 예전에는 조용히 무시되거나 행 ID upsert에서 `-1`을 반환했다. 리스트 upsert 안에서 이 예외가 나면 호출 전체가 롤백된다.
3. 경로는 기기마다 `sqlite_version()`으로 정해진다. 번들 드라이버는 항상 네이티브 경로를 타고, Android 드라이버는 API 30 이상에서 타며 그 아래에서는 기존 동작을 유지한다.
4. 보조 unique 키가 있는 테이블의 upsert를 찾아서 중복이 무슨 뜻인지 정하고, 명시적인 `ON CONFLICT (column)` 쿼리나 예외 처리, `@Insert(IGNORE)`로 그 뜻을 코드에 적어 두자.

## 참고 자료

- AndroidX Room 3 릴리스 노트 (3.1.0-rc01, 2026년 12월 18일): https://developer.android.com/jetpack/androidx/releases/room3
- AndroidX SQLite 릴리스 노트 (2.8.0-rc01): https://developer.android.com/jetpack/androidx/releases/sqlite
- AndroidX Room 2.x 릴리스 노트: https://developer.android.com/jetpack/androidx/releases/room
- 커밋 `ea5fd98`, "Optimize @Upsert DAO functions to use native INSERT ON CONFLICT": https://android.googlesource.com/platform/frameworks/support/+/ea5fd98c74471c82ef90582e540c56b2fa055e00
- 커밋 `c366e94`, "Optimize row-ID-returning @Upsert DAO functions on SQLite 3.24+": https://android.googlesource.com/platform/frameworks/support/+/c366e948bcd44688d6cb87d9dd0e22abe5bf1c31
- `c366e94` 시점의 `EntityUpsertAdapter.kt`: https://android.googlesource.com/platform/frameworks/support/+/c366e948bcd44688d6cb87d9dd0e22abe5bf1c31/room3/room3-runtime/src/commonMain/kotlin/androidx/room3/EntityUpsertAdapter.kt
- `c366e94` 시점의 `EntityUpsertAdapterWriter.kt`: https://android.googlesource.com/platform/frameworks/support/+/c366e948bcd44688d6cb87d9dd0e22abe5bf1c31/room3/room3-compiler/src/main/kotlin/androidx/room3/writer/EntityUpsertAdapterWriter.kt
- SQLite, "UPSERT": https://sqlite.org/lang_upsert.html
- SQLite, "ON CONFLICT clause" (기본 ABORT 해결 방식): https://sqlite.org/lang_conflict.html
- SQLite, 코어 함수 (`changes()`, `last_insert_rowid()`): https://sqlite.org/lang_corefunc.html
- Android, `android.database.sqlite` 패키지 요약 (API 레벨별 SQLite 버전): https://developer.android.com/reference/android/database/sqlite/package-summary
