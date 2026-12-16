---
title: "DataStore 1.4.0-alpha01: 너무 일찍 실행된 fsync, 그리고 1.3.0에서 typed DataStore를 지키는 방법"
tags: [android, datastore, kotlin, okio]
english_post: /blog/datastore-1-4-okio-fsync-ordering-serializer-flush/
---

DataStore는 Android 앱이 작은 설정값을 `SharedPreferences`보다 안전하게 저장하도록 만든 라이브러리다. 그 약속의 큰 부분이 크래시 안전성이다. 새 버전을 임시(scratch) 파일에 쓰고, `fsync`하고, 기존 파일 위로 원자적으로 rename한다. 쓰는 도중에 기기 전원이 나가도 남는 것은 이전 데이터나 새 데이터 둘 중 하나여야 하고, 둘이 섞이면 안 된다.

2026년 12월 16일에 나온 AndroidX DataStore **1.4.0-alpha01**에는 아주 흔한 구성에서 이 약속에 빈틈이 있었다는 것을 보여 주는 버그 수정이 들어 있다. 릴리스 노트에 따르면, sink를 flush하지 않는 serializer가 쓴 파일은 "8 KiB 미만이면 0으로 채워진 채로, 더 큰 파일이면 끝부분 최대 8 KiB가 빠진 채로 남을 수 있었고, 갑작스러운 전원 차단 뒤 `CorruptionException`을 일으켰다".

노트는 짧다. 어떤 API가 영향을 받는지, alpha로 올릴 수 없다면 무엇을 해야 하는지는 말하지 않는다. 이 글에서는 1.3.0과 1.4.0-alpha01 소스를 비교하고, JVM에서 쓰기 순서를 재현하고, 어떤 serializer가 여기에 걸리는지 확인한다. 공식 DataStore 가이드에 나오는 serializer 예제 두 개도 포함된다. 이번 alpha의 또 다른 변경인 `fetchCurrentData()`도 함께 다룬다.

## 사용한 버전

| 구성 요소 | 버전 |
|---|---|
| `androidx.datastore:datastore-core` / `datastore-core-okio` (JVM 아티팩트) | 1.3.0 (2026년 10월 21일), 1.4.0-alpha01 (2026년 12월 16일) |
| Okio (`okio-jvm`, 두 DataStore POM이 의존하는 버전) | 3.17.0 |
| kotlinx.coroutines | 1.11.0 |
| kotlinx.serialization JSON + `json-okio` | 1.13.0 |
| `protobuf-javalite` | 4.37.0 |
| Kotlin 컴파일러 | 2.5.0 |
| JDK | OpenJDK 21.0.13 |

아래의 Kotlin 코드는 모두 Google Maven과 Maven Central에서 받은 실제 아티팩트에 대해 `kotlinc`로 컴파일했고, 두 DataStore 버전 각각에 대해 JVM에서 실행했다. Android 기기에서는 아무것도 실행하지 않았고, 실제로 전원을 끊어 보지도 않았다. 쓰기 순서는 직접 측정한 것이고, 전원 차단 시 어떤 결과가 나오는지는 릴리스 노트의 설명을 따른 것이다.

## 배경: 두 가지 storage 백엔드

DataStore는 "바이트가 무엇인가"(serializer)와 "바이트가 어디로 가는가"(`Storage`)를 분리한다. Android에는 파일 기반 storage가 두 가지 있다.

- **`FileStorage`**는 `java.io`를 쓴다. `FileOutputStream`을 열고, `Serializer.writeTo(t, output)`를 호출한 뒤 `stream.fd.sync()`를 호출한다. 스트림에 버퍼가 없고 sync가 serializer가 반환된 뒤에 오기 때문에, 이 경로는 문제가 없었다. 코드도 1.3.0과 1.4.0-alpha01에서 똑같다.
- **`OkioStorage`**는 Okio를 쓴다. `FileHandle`을 열어 `BufferedSink`로 감싸고, `OkioSerializer.writeTo(t, sink)`를 호출한 뒤 `FileHandle.flush()`를 호출한다. JVM과 Android에서 Okio는 이 flush를 `randomAccessFile.fd.sync()`로 구현한다. 즉 진짜 `fsync`다.

두 storage 모두 `<name>.tmp`에 쓴 다음 실제 파일 위로 옮긴다.

중요한 것은 어떤 storage를 쓰게 되느냐다. 1.3.0과 1.4.0-alpha01 소스에서 확인한 내용은 이렇다.

- typed **`Context.dataStore(fileName, serializer)`** 프로퍼티 delegate(그리고 `deviceProtectedDataStore`)는 `OkioStorage`를 만든다. 내 `java.io` `Serializer`는 내부 클래스 `OkioSerializerWrapper`로 감싸지고, 이 래퍼는 `delegate.writeTo(t, sink.outputStream())`을 호출한다. delegate는 1.1.0부터 이렇게 동작했다. 1.1.0, 1.2.1, 1.3.0을 확인했다.
- `DataStoreFactory.create(serializer, produceFile)`와 `MultiProcessDataStoreFactory.create(...)`는 `FileStorage`를 쓴다.
- Android와 JVM에서 Preferences DataStore(`preferencesDataStore`, `PreferenceDataStoreFactory.create`/`createWithPath`)는 `FileStorage`를 쓴다. 게다가 Preferences의 Okio serializer는 어차피 `sink.flush()`를 호출한다.

즉 가이드가 typed DataStore용으로 권하는 delegate가 바로 Okio를 거치는 경로다.

## 버그: 버퍼가 쓰이기 전에 fsync

1.3.0의 `OkioStorage`에서 쓰기 부분은 이렇다. 1.1.0과 1.2.1에도 같은 세 줄이 있다.

```kotlin
handle.sink().buffer().use { sink ->
    serializer.writeTo(value, sink)
    handle.flush()
}
```

1.4.0-alpha01에서는 이렇게 바뀌었다.

```kotlin
// Flush the FileHandle only after the buffered sink closes so that all buffered
// bytes (up to one 8 KiB Okio segment) are written to the FileHandle before fsync.
handle.sink().buffer().use { sink -> serializer.writeTo(value, sink) }
handle.flush()
```

`BufferedSink`는 바이트를 메모리에 모아 둔다. 8,192바이트짜리 세그먼트 하나가 가득 차면 그 세그먼트를 파일에 쓴다. 그보다 짧은 나머지는 누군가 `emit()`, `flush()`, `close()`를 호출할 때까지 메모리에 남는다. 1.3.0에서는 `handle.flush()`가 `use` 블록 안에서 실행되므로 `close()`보다 먼저 실행된다. serializer가 마지막 바이트를 내보내지 않았다면, `fsync`는 가득 찬 세그먼트만 커버한다. 나머지 꼬리는 잠시 뒤 `use`가 sink를 닫을 때 파일에 쓰인다. 그 뒤에 이 바이트를 sync하는 코드는 없다. 그리고 임시 파일이 실제 파일 위로 rename된다.

## 직접 확인하기

순서를 눈으로 보려고 Okio의 `FileSystem`을 감싸서, 파일 핸들에 도달하는 모든 write와 모든 `fsync`를 기록했다. `OkioStorage`는 생성자 파라미터로 `FileSystem`을 받기 때문에 리플렉션이 필요 없다.

```kotlin
import okio.FileHandle
import okio.FileSystem
import okio.ForwardingFileSystem
import okio.Path

// Logs every byte that reaches the file and every fsync, so we can see
// which bytes were on disk when DataStore asked for durability.
class RecordingFileSystem(
    delegate: FileSystem,
    private val log: MutableList<String>,
) : ForwardingFileSystem(delegate) {

    override fun openReadWrite(file: Path, mustCreate: Boolean, mustExist: Boolean): FileHandle =
        RecordingFileHandle(super.openReadWrite(file, mustCreate, mustExist), file.name, log)

    override fun atomicMove(source: Path, target: Path) {
        log += "rename ${source.name} -> ${target.name}"
        super.atomicMove(source, target)
    }
}

private class RecordingFileHandle(
    private val delegate: FileHandle,
    private val name: String,
    private val log: MutableList<String>,
) : FileHandle(readWrite = true) {
    private var written = 0L

    override fun protectedWrite(fileOffset: Long, array: ByteArray, arrayOffset: Int, byteCount: Int) {
        written += byteCount
        log += "  write $byteCount bytes to $name"
        delegate.write(fileOffset, array, arrayOffset, byteCount)
    }

    override fun protectedFlush() {
        log += "  fsync $name ($written bytes written so far)"
        delegate.flush()
    }

    override fun protectedRead(fileOffset: Long, array: ByteArray, arrayOffset: Int, byteCount: Int): Int =
        delegate.read(fileOffset, array, arrayOffset, byteCount)

    override fun protectedResize(size: Long) = delegate.resize(size)
    override fun protectedSize(): Long = delegate.size()
    override fun protectedClose() {
        log += "  close $name ($written bytes total)"
        delegate.close()
    }
}
```

드라이버는 대부분의 serializer가 하는 일, 즉 쓰고 반환하는 serializer로 값 하나를 쓴다.

```kotlin
import androidx.datastore.core.DataStore
import androidx.datastore.core.okio.OkioSerializer
import androidx.datastore.core.okio.OkioStorage
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.runBlocking
import okio.BufferedSink
import okio.BufferedSource
import okio.FileSystem

data class Settings(val note: String = "")

// Typical serializer: writes its bytes and returns. No flush.
object NoFlushSerializer : OkioSerializer<Settings> {
    override val defaultValue = Settings()
    override suspend fun readFrom(source: BufferedSource) = Settings(source.readUtf8())
    override suspend fun writeTo(t: Settings, sink: BufferedSink) {
        sink.writeUtf8(t.note)
    }
}

// Same serializer, but it pushes its buffered bytes to the file before returning.
object FlushingSerializer : OkioSerializer<Settings> {
    override val defaultValue = Settings()
    override suspend fun readFrom(source: BufferedSource) = Settings(source.readUtf8())
    override suspend fun writeTo(t: Settings, sink: BufferedSink) {
        sink.writeUtf8(t.note)
        sink.flush()
    }
}

fun writeOnce(label: String, serializer: OkioSerializer<Settings>, size: Int) = runBlocking {
    val dir = FileSystem.SYSTEM_TEMPORARY_DIRECTORY / "ds-demo-${System.nanoTime()}"
    val log = mutableListOf<String>()
    val job = SupervisorJob() // DataStore.Builder rejects a context without a Job
    val store: DataStore<Settings> =
        DataStore.Builder(
                storage = OkioStorage(RecordingFileSystem(FileSystem.SYSTEM, log), serializer) {
                    dir / "settings.txt"
                },
                context = Dispatchers.IO + job,
            )
            .build()

    store.updateData { Settings("x".repeat(size)) }
    val readBack = store.data.first().note.length

    println("== $label, $size-byte payload (read back $readBack bytes)")
    log.forEach(::println)
    job.cancel()
}

fun main() {
    writeOnce("NoFlushSerializer", NoFlushSerializer, size = 300)
    writeOnce("NoFlushSerializer", NoFlushSerializer, size = 20_000)
    writeOnce("FlushingSerializer", FlushingSerializer, size = 300)
}
```

(참고로 처음에는 `DataStore.Builder`에 `Dispatchers.IO`만 넘겼더니 `IllegalStateException: Missing Job on Coroutine context`로 실패했다. 프로퍼티 delegate는 `Job`을 알아서 붙여 주지만 builder는 그렇지 않다.)

**1.3.0** 결과:

```text
== NoFlushSerializer, 300-byte payload (read back 300 bytes)
  fsync settings.txt.tmp (0 bytes written so far)
  write 300 bytes to settings.txt.tmp
  close settings.txt.tmp (300 bytes total)
rename settings.txt.tmp -> settings.txt
== NoFlushSerializer, 20000-byte payload (read back 20000 bytes)
  write 8192 bytes to settings.txt.tmp
  write 8192 bytes to settings.txt.tmp
  fsync settings.txt.tmp (16384 bytes written so far)
  write 3616 bytes to settings.txt.tmp
  close settings.txt.tmp (20000 bytes total)
rename settings.txt.tmp -> settings.txt
== FlushingSerializer, 300-byte payload (read back 300 bytes)
  write 300 bytes to settings.txt.tmp
  fsync settings.txt.tmp (300 bytes written so far)
  fsync settings.txt.tmp (300 bytes written so far)
  close settings.txt.tmp (300 bytes total)
rename settings.txt.tmp -> settings.txt
```

**1.4.0-alpha01** 결과:

```text
== NoFlushSerializer, 300-byte payload (read back 300 bytes)
  write 300 bytes to settings.txt.tmp
  fsync settings.txt.tmp (300 bytes written so far)
  close settings.txt.tmp (300 bytes total)
rename settings.txt.tmp -> settings.txt
== NoFlushSerializer, 20000-byte payload (read back 20000 bytes)
  write 8192 bytes to settings.txt.tmp
  write 8192 bytes to settings.txt.tmp
  write 3616 bytes to settings.txt.tmp
  fsync settings.txt.tmp (20000 bytes written so far)
  close settings.txt.tmp (20000 bytes total)
rename settings.txt.tmp -> settings.txt
== FlushingSerializer, 300-byte payload (read back 300 bytes)
  write 300 bytes to settings.txt.tmp
  fsync settings.txt.tmp (300 bytes written so far)
  fsync settings.txt.tmp (300 bytes written so far)
  close settings.txt.tmp (300 bytes total)
rename settings.txt.tmp -> settings.txt
```

릴리스 노트와 정확히 일치한다. 1.3.0에서 작은 값은 `fsync`가 실행될 때 디스크에 **0바이트**가 있었다. 20,000바이트 값은 16,384바이트가 sync되었고, 3,616바이트 꼬리는 그 뒤에 쓰였다. 모든 실행에서 데이터는 정상적으로 다시 읽힌다. 프로세스가 죽지 않았기 때문이다. 문제는 OS가 그 바이트를 디스크에 쓰기 전에 페이지 캐시를 잃을 때만 생기고, 그것이 노트가 말하는 전원 차단 상황이다.

## 어떤 serializer가 영향을 받나?

같은 하네스로, 실제 프로젝트에 있을 법한 serializer들을 돌려 봤다. "영향 있음"은 1.3.0에서 바이트가 쓰이기 전에 `fsync`가 실행되었다는 뜻이다.

| Serializer | Storage 경로 | 1.3.0 |
|---|---|---|
| 가이드의 proto serializer, `t.writeTo(output)`, delegate의 래퍼 경유 | `OkioStorage` | 영향 있음: 0바이트에서 fsync |
| 가이드의 JSON serializer, `output.write(bytes)`, 래퍼 경유 | `OkioStorage` | 영향 있음: 0바이트에서 fsync |
| `Json.encodeToBufferedSink`를 쓰는 `OkioSerializer` (kotlinx.serialization 1.13.0) | `OkioStorage` | 영향 있음: 0바이트에서 fsync |
| 마지막에 `flush()`나 `emit()`을 호출하는 serializer | `OkioStorage` | 영향 없음 |
| Android/JVM의 Preferences DataStore | `FileStorage` | 영향 없음 |
| `DataStoreFactory.create(serializer, produceFile)` | `FileStorage` | 영향 없음 |

`java.io` 두 줄은 JVM에서 Android delegate를 쓸 수 없어서, 내부 클래스 `OkioSerializerWrapper`의 본문(세 줄)을 내 클래스에 그대로 옮기고, delegate와 똑같이 `OkioStorage`에 넘겼다.

```kotlin
// Same body as the internal OkioSerializerWrapper that the
// Context.dataStore(fileName, serializer) delegate puts around your Serializer.
class DelegateLikeWrapper<T>(private val delegate: Serializer<T>) : OkioSerializer<T> {
    override val defaultValue: T get() = delegate.defaultValue
    override suspend fun readFrom(source: BufferedSource): T = delegate.readFrom(source.inputStream())
    override suspend fun writeTo(t: T, sink: BufferedSink) = delegate.writeTo(t, sink.outputStream())
}

// The proto serializer shape from the DataStore guide.
object GuideProtoSerializer : Serializer<StringValue> {
    override val defaultValue: StringValue = StringValue.getDefaultInstance()
    override suspend fun readFrom(input: InputStream): StringValue = StringValue.parseFrom(input)
    override suspend fun writeTo(t: StringValue, output: OutputStream) = t.writeTo(output)
}
```

1.3.0에서는 `fsync settings.pb.tmp (0 bytes written so far)` 다음에 `write 7 bytes`가 찍힌다. protobuf의 `writeTo(OutputStream)`은 자기 바이트를 스트림에 밀어 넣지만, 스트림을 flush하지는 않는다. 그래서 바이트가 Okio 버퍼에 머문다.

## 1.3.0을 쓰고 있다면 할 일

**1. `OkioSerializer`를 직접 작성한다면 `writeTo` 끝에서 `sink.emit()`을 호출한다.** Okio 문서는 `emit()`을 "`flush`와 비슷하지만 더 약한" 동작으로 설명한다. 버퍼의 바이트를 아래쪽 sink로 넘기기만 하고, 그 sink를 flush하지는 않는다. 여기서는 바이트가 추가 `fsync` 없이 파일 핸들에 도달한다는 뜻이다.

```kotlin
// Workaround for OkioSerializer on DataStore 1.1.0..1.3.0: emit() hands the
// buffered bytes to the file without calling flush() (so no extra fsync).
object EmittingSerializer : OkioSerializer<Settings> {
    override val defaultValue = Settings()
    override suspend fun readFrom(source: BufferedSource) = Settings(source.readUtf8())
    override suspend fun writeTo(t: Settings, sink: BufferedSink) {
        sink.writeUtf8(t.note)
        sink.emit()
    }
}
```

두 버전 모두에서 로그를 보면 모든 바이트가 한 번의 `fsync` 전에 쓰인다(20,000바이트라면 8192 + 8192 + 3616 다음에 `fsync ... (20000 bytes written so far)`). `Json.encodeToBufferedSink`를 쓴다면 그 뒤에 `sink.emit()`을 호출하면 된다.

**2. delegate용 `java.io` `Serializer`를 작성한다면 `writeTo` 끝에서 `output.flush()`를 호출한다.** `sink.outputStream()`이 돌려주는 스트림에는 `emit()`이 없다. 이 스트림의 `flush()`는 `BufferedSink`를 flush하고, 그러면 파일 핸들도 sync된다. 그래서 `fsync`가 한 번 더 일어나고, 로그에서도 보인다.

```kotlin
// The same serializer with one extra line.
object FlushingProtoSerializer : Serializer<StringValue> {
    override val defaultValue: StringValue = StringValue.getDefaultInstance()
    override suspend fun readFrom(input: InputStream): StringValue = StringValue.parseFrom(input)
    override suspend fun writeTo(t: StringValue, output: OutputStream) {
        t.writeTo(output)
        output.flush()
    }
}
```

```text
== FlushingProtoSerializer
  write 7 bytes to settings.pb.tmp
  fsync settings.pb.tmp (7 bytes written so far)
  fsync settings.pb.tmp (7 bytes written so far)
  close settings.pb.tmp (7 bytes total)
rename settings.pb.tmp -> settings.pb
```

이 추가 sync는 1.4.0-alpha01에서도 그대로 남으므로, 업그레이드한 뒤에는 이 줄을 지워도 된다. 실제 플래시 저장 장치에서 `fsync` 한 번이 얼마나 비싼지는 측정하지 않았다. 가끔 쓰는 작은 설정 파일이라면 나는 감수하겠다. `FileStorage` 경로에서는 같은 `flush()`가 무해하다. 거기서는 `FileOutputStream.flush()`가 아무 일도 하지 않는다.

**3. `corruptionHandler`를 넘긴다.** delegate는 `ReplaceFileCorruptionHandler<T>`를 받는다. 손상된 파일을 읽게 되면, DataStore는 읽을 때마다 예외를 던지는 대신 내가 반환한 값으로 파일을 교체한다. 단, `readFrom`이 잘못된 바이트를 `CorruptionException`으로 바꿔 줄 때만 도움이 된다. 가이드의 serializer들은 그렇게 한다. 0바이트 일곱 개가 올바른 proto가 아님도 확인했다. `StringValue.parseFrom(ByteArray(7))`은 `InvalidProtocolBufferException: Protocol message contained an invalid tag (zero)`를 던진다.

**4. 또는 업그레이드한다.** 1.4.0-alpha01은 `OkioStorage` 안에서 모든 serializer에 대해 이 문제를 고친다. alpha를 프로덕션에 써도 되는지는 팀이 판단할 일이다. 1번과 2번 방법은 1.1.0 이후 모든 버전에서 동작한다.

## 또 다른 변경: `fetchCurrentData()`

1.4.0-alpha01에는 한 번만 읽을 때 쓰는 `DataStore.fetchCurrentData()`도 추가되었다.

```kotlin
val current = store.fetchCurrentData()   // instead of store.data.first()
```

소스에서 확인한 내용은 다음과 같다.

- JVM/Android에서는 기본 구현이 `data.first()`인 인터페이스 메서드다. `data`와 `updateData`만 구현한 fake도 계속 컴파일된다. `MutableStateFlow`로 만든 직접 작성한 `FakeDataStore`도 이 기본 구현을 통해 갱신된 값을 돌려줬다. 1.3.0에서는 같은 호출이 `unresolved reference 'fetchCurrentData'`로 실패한다.
- 실제 구현인 `DataStoreImpl`은 이 메서드를 override한다. `data`와 같은 초기 읽기(`readState(requireLock = false)`)를 실행하고, `Flow`를 만들어 collect하지 않고 값을 바로 반환한다. 캐시된 버전이 최신이면 이 읽기는 메모리에서 끝난다.
- KDoc은 이 메서드가 "엄격히 일회성 읽기용"이라고 말한다. 변경을 관찰해야 한다면 계속 `data`를 collect하면 된다.
- 라이브러리 내부 전용(restricted)이던 `currentData()`는 이 메서드로 대체되며 deprecated 되었다.

릴리스 노트는 이를 "더 빠른 데이터 접근"이라고 부른다. 벤치마크는 하지 않았으니 수치는 말할 수 없다. 다만 `suspend` 코드에서 한 번 읽는 코드가 더 분명해지는 것은 확실하다.

## 이 분석의 한계

- **전원 차단 테스트는 없다.** 로그가 증명하는 것은 write와 `fsync`의 순서다. 실제로 전원이 끊겼을 때 무엇이 남는지는 커널과 파일 시스템에 달려 있다. 0으로 채워지거나 잘리는 결과는 내 테스트가 아니라 릴리스 노트에서 온 것이다.
- **기기는 없다.** 모든 것을 `okio-jvm`으로 JVM에서 실행했다. Android 앱이 쓰는 것과 같은 Okio 아티팩트이고, 같은 `JvmFileHandle`/`RandomAccessFile` 코드 경로다. Android delegate는 소스를 읽었을 뿐 실행하지는 않았다.
- **래퍼는 복사본이다.** `OkioSerializerWrapper`는 internal이라서 그 본문을 복사해 테스트했다. 복사본은 1.3.0과 1.4.0-alpha01 소스와 직접 대조했다.
- **버전 범위.** 버그가 있는 순서는 1.1.0, 1.2.1, 1.3.0 소스에서 확인했다. 모든 패치 릴리스를 확인하지는 않았다.

## 정리

- typed `Context.dataStore(...)` delegate를 쓴다면 쓰기는 `OkioStorage`를 거친다. 1.1.0부터 1.3.0까지는 serializer가 Okio 버퍼에 남긴 바이트가 `fsync` 전이 아니라 후에 쓰였다.
- 가이드에 있는 proto와 JSON serializer도 flush하지 않으므로 영향을 받는다. Android의 Preferences DataStore와 `File` 기반 팩토리는 영향이 없다.
- 1.3.0에서는 `OkioSerializer.writeTo` 끝에 `sink.emit()`을, `java.io` `Serializer.writeTo` 끝에 `output.flush()`를 넣자. `ReplaceFileCorruptionHandler`도 함께 넘기자.
- 1.4.0-alpha01은 라이브러리 안에서 순서를 고쳤고, 일회성 읽기를 위한 `fetchCurrentData()`를 추가했다.

## References

- AndroidX DataStore release notes (1.4.0-alpha01, December 16, 2026; 1.3.0, October 21, 2026): https://developer.android.com/jetpack/androidx/releases/datastore
- DataStore guide (serializer and delegate examples): https://developer.android.com/topic/libraries/architecture/datastore
- `DataStore` API reference: https://developer.android.com/reference/kotlin/androidx/datastore/core/DataStore
- `ReplaceFileCorruptionHandler` API reference: https://developer.android.com/reference/kotlin/androidx/datastore/core/handlers/ReplaceFileCorruptionHandler
- `OkioStorage.kt` (AndroidX source): https://github.com/androidx/androidx/blob/androidx-main/datastore/datastore-core-okio/src/commonMain/kotlin/androidx/datastore/core/okio/OkioStorage.kt
- `DataStoreDelegate.android.kt` (AndroidX source): https://github.com/androidx/androidx/blob/androidx-main/datastore/datastore/src/androidMain/kotlin/androidx/datastore/DataStoreDelegate.android.kt
- `DataStore.kt` (AndroidX source, `fetchCurrentData` KDoc): https://github.com/androidx/androidx/blob/androidx-main/datastore/datastore-core/src/commonMain/kotlin/androidx/datastore/core/DataStore.kt
- Okio 3.17.0 `BufferedSink.kt` (`emit()` vs `flush()`): https://github.com/square/okio/blob/parent-3.17.0/okio/src/commonMain/kotlin/okio/BufferedSink.kt
- Okio 3.17.0 `JvmFileHandle.kt` (`flush` is `fd.sync()`): https://github.com/square/okio/blob/parent-3.17.0/okio/src/jvmMain/kotlin/okio/JvmFileHandle.kt
