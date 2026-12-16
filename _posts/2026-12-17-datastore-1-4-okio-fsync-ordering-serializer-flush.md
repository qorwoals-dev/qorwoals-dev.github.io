---
title: "DataStore 1.4.0-alpha01: the fsync that ran too early, and how to protect typed DataStore on 1.3.0"
tags: [android, datastore, kotlin, okio]
---

DataStore exists to give Android apps a safer place for small settings than `SharedPreferences`. A big part of that promise is crash safety: write a new version to a scratch file, `fsync` it, then atomically rename it over the old file. If the device loses power halfway through, you should end up with either the old data or the new data, not a mix.

AndroidX DataStore **1.4.0-alpha01**, released on December 16, 2026, contains a bug fix that shows this promise had a gap for a very common setup. The release note says that files written by serializers that do not flush their sink "could be left zero-filled (when under 8 KiB) or missing trailing bytes (up to 8 KiB on larger files), causing `CorruptionException` after an abrupt power loss."

The note is short. It doesn't say which APIs are affected or what to do if you can't move to an alpha. In this post I compare the 1.3.0 and 1.4.0-alpha01 source, reproduce the write ordering on the JVM, and check which serializers hit it. That includes the two serializer examples in the official DataStore guide. I also cover the other change in this alpha, `fetchCurrentData()`.

## Versions used

| Component | Version |
|---|---|
| `androidx.datastore:datastore-core` / `datastore-core-okio` (JVM artifacts) | 1.3.0 (October 21, 2026) and 1.4.0-alpha01 (December 16, 2026) |
| Okio (`okio-jvm`, the version both DataStore POMs depend on) | 3.17.0 |
| kotlinx.coroutines | 1.11.0 |
| kotlinx.serialization JSON + `json-okio` | 1.13.0 |
| `protobuf-javalite` | 4.37.0 |
| Kotlin compiler | 2.5.0 |
| JDK | OpenJDK 21.0.13 |

I compiled every Kotlin snippet below with `kotlinc` against the real artifacts from Google Maven and Maven Central, and ran them on the JVM against both DataStore versions. I didn't run anything on an Android device, and I didn't cut power to anything. The write ordering is measured; the effect of a power loss comes from the release note.

## Background: two storage back ends

DataStore separates "what the bytes are" (a serializer) from "where the bytes go" (a `Storage`). On Android there are two file-based storages:

- **`FileStorage`** works with `java.io`. It opens a `FileOutputStream`, calls your `Serializer.writeTo(t, output)`, then calls `stream.fd.sync()`. The stream is unbuffered and the sync comes after your serializer returns, so this path was fine. Its code is identical in 1.3.0 and 1.4.0-alpha01.
- **`OkioStorage`** works with Okio. It opens a `FileHandle`, wraps it in a `BufferedSink`, calls your `OkioSerializer.writeTo(t, sink)`, then calls `FileHandle.flush()`. On the JVM and Android, Okio implements that flush as `randomAccessFile.fd.sync()`, which is a real `fsync`.

Both storages write to `<name>.tmp` and then move it over the real file.

The important detail is which storage you get. I checked this in the 1.3.0 and 1.4.0-alpha01 sources:

- The typed **`Context.dataStore(fileName, serializer)`** property delegate (and `deviceProtectedDataStore`) builds an `OkioStorage`. It wraps your `java.io` `Serializer` in an internal `OkioSerializerWrapper`, which calls `delegate.writeTo(t, sink.outputStream())`. The delegate has done this since 1.1.0; I checked 1.1.0, 1.2.1 and 1.3.0.
- `DataStoreFactory.create(serializer, produceFile)` and `MultiProcessDataStoreFactory.create(...)` use `FileStorage`.
- On Android and the JVM, Preferences DataStore (`preferencesDataStore` and `PreferenceDataStoreFactory.create`/`createWithPath`) uses `FileStorage`. Its Okio serializer calls `sink.flush()` anyway.

So the delegate that the guide recommends for typed DataStore is the one that goes through Okio.

## The bug: fsync before the buffer is written

Here is the write in `OkioStorage` in 1.3.0. The same three lines are in 1.1.0 and 1.2.1:

```kotlin
handle.sink().buffer().use { sink ->
    serializer.writeTo(value, sink)
    handle.flush()
}
```

And here it is in 1.4.0-alpha01:

```kotlin
// Flush the FileHandle only after the buffered sink closes so that all buffered
// bytes (up to one 8 KiB Okio segment) are written to the FileHandle before fsync.
handle.sink().buffer().use { sink -> serializer.writeTo(value, sink) }
handle.flush()
```

A `BufferedSink` keeps bytes in memory. When a whole 8,192-byte segment fills up, it writes that segment to the file. Anything shorter stays in memory until something calls `emit()`, `flush()` or `close()`. In 1.3.0, `handle.flush()` runs inside `use`, so it runs before `close()`. If your serializer didn't push its last bytes out, the `fsync` covers only the full segments. The tail reaches the file a moment later, when `use` closes the sink. Nothing syncs it after that. Then the scratch file is renamed over the real one.

## Watching it happen

To see the order, I wrapped Okio's `FileSystem` and logged every write that reaches the file handle and every `fsync`. Since `OkioStorage` takes a `FileSystem` as a constructor parameter, this needs no reflection:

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

The driver writes one value through a serializer that does what most serializers do: write and return.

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

(A side note: my first version passed only `Dispatchers.IO` to `DataStore.Builder`. It failed with `IllegalStateException: Missing Job on Coroutine context`. The property delegate adds a `Job` for you, but the builder doesn't.)

On **1.3.0**:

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

On **1.4.0-alpha01**:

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

This matches the release note exactly. On 1.3.0, a small value had **0 bytes** on disk when `fsync` ran. A 20,000-byte value had 16,384 bytes synced and a 3,616-byte tail written afterwards. In every run the data reads back correctly, because the process didn't die. Nothing goes wrong until the OS loses its page cache before writing those bytes, and that is the power-loss case the note describes.

## Which serializers are affected?

I ran the same harness with serializers you are likely to have. "Affected" means that on 1.3.0 the `fsync` ran before the bytes were written.

| Serializer | Storage path | 1.3.0 |
|---|---|---|
| Guide's proto serializer, `t.writeTo(output)`, via the delegate's wrapper | `OkioStorage` | Affected: fsync at 0 bytes |
| Guide's JSON serializer, `output.write(bytes)`, via the wrapper | `OkioStorage` | Affected: fsync at 0 bytes |
| `OkioSerializer` using `Json.encodeToBufferedSink` (kotlinx.serialization 1.13.0) | `OkioStorage` | Affected: fsync at 0 bytes |
| Any serializer that calls `flush()` or `emit()` at the end | `OkioStorage` | Not affected |
| Preferences DataStore on Android/JVM | `FileStorage` | Not affected |
| `DataStoreFactory.create(serializer, produceFile)` | `FileStorage` | Not affected |

For the two `java.io` rows I couldn't use the Android delegate on the JVM. Instead I copied the body of the internal `OkioSerializerWrapper` (three lines) into my own class and gave it to `OkioStorage`, exactly as the delegate does:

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

On 1.3.0 that prints `fsync settings.pb.tmp (0 bytes written so far)` followed by `write 7 bytes`. Protobuf's `writeTo(OutputStream)` pushes its own bytes into the stream, but it doesn't flush the stream. The bytes stop in Okio's buffer.

## What to do if you are on 1.3.0

**1. If you write an `OkioSerializer`, end `writeTo` with `sink.emit()`.** Okio documents `emit()` as "like `flush`, but weaker": it moves buffered bytes to the underlying sink without flushing it. Here that means the bytes reach the file handle without an extra `fsync`:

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

On both versions, the log shows all bytes written before the single `fsync` (for 20,000 bytes: 8192 + 8192 + 3616, then `fsync ... (20000 bytes written so far)`). If you use `Json.encodeToBufferedSink`, call `sink.emit()` after it.

**2. If you write a `java.io` `Serializer` for the delegate, end `writeTo` with `output.flush()`.** The stream from `sink.outputStream()` has no `emit()`. Its `flush()` flushes the `BufferedSink`, which also syncs the file handle. That costs a second `fsync`, which you can see in the log:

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

The extra sync is still there on 1.4.0-alpha01, so you may want to remove the line after you upgrade. I didn't measure how much a second `fsync` costs on real flash storage. For small settings files written now and then, I'd accept it. The same `flush()` is harmless on the `FileStorage` path, where `FileOutputStream.flush()` does nothing.

**3. Pass a `corruptionHandler`.** The delegate accepts `ReplaceFileCorruptionHandler<T>`. If a damaged file is ever read, DataStore replaces it with the value you return instead of throwing on every read. This only helps if your `readFrom` turns bad bytes into `CorruptionException`, as the guide's serializers do. I checked that seven zero bytes are not a valid proto: `StringValue.parseFrom(ByteArray(7))` throws `InvalidProtocolBufferException: Protocol message contained an invalid tag (zero)`.

**4. Or upgrade.** 1.4.0-alpha01 fixes this inside `OkioStorage` for every serializer. Whether an alpha is acceptable in production is your team's call. Options 1 and 2 work on every version from 1.1.0 on.

## The other change: `fetchCurrentData()`

1.4.0-alpha01 also adds `DataStore.fetchCurrentData()`, for one-time reads:

```kotlin
val current = store.fetchCurrentData()   // instead of store.data.first()
```

From the source:

- On JVM/Android it is an interface method with a default body, `data.first()`. Fakes that implement only `data` and `updateData` keep compiling. A hand-written `FakeDataStore` built on a `MutableStateFlow` returned the updated value through the default. Against 1.3.0 the same call fails with `unresolved reference 'fetchCurrentData'`.
- The real implementation, `DataStoreImpl`, overrides it. It runs the same initial read as `data` (`readState(requireLock = false)`) and returns the value directly, without building and collecting a `Flow`. If the cached version is current, that read comes from memory.
- The KDoc says it is "strictly for one-time reads". Keep collecting `data` when you need to observe changes.
- An internal, library-restricted `currentData()` is now deprecated in favor of it.

The release note calls this "faster data access". I didn't benchmark it, so I can't put a number on that. It does make one-shot reads in `suspend` code clearer.

## Limitations of this analysis

- **No power-loss test.** The logs prove the order of writes and `fsync`. What actually survives a power cut depends on the kernel and file system. The zero-filled and truncated results come from the release note, not from my tests.
- **No device.** Everything ran on the JVM with `okio-jvm`. That is the same Okio artifact Android apps use, and the same `JvmFileHandle`/`RandomAccessFile` code path. I read the Android delegate's source but didn't run it.
- **The wrapper is a copy.** `OkioSerializerWrapper` is internal, so I tested a copy of its body. I compared the copy with the 1.3.0 and 1.4.0-alpha01 source by hand.
- **Version range.** I checked the buggy ordering in the sources of 1.1.0, 1.2.1 and 1.3.0, not every patch release.

## Takeaways

- If you use the typed `Context.dataStore(...)` delegate, your writes go through `OkioStorage`. From 1.1.0 through 1.3.0, any bytes your serializer left in Okio's buffer were written after the `fsync`, not before it.
- The guide's own proto and JSON serializers don't flush, so they are affected. Preferences DataStore on Android and the `File`-based factories are not.
- On 1.3.0, end `OkioSerializer.writeTo` with `sink.emit()`, or end a `java.io` `Serializer.writeTo` with `output.flush()`. Add a `ReplaceFileCorruptionHandler` as well.
- 1.4.0-alpha01 fixes the ordering in the library and adds `fetchCurrentData()` for one-shot reads.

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
