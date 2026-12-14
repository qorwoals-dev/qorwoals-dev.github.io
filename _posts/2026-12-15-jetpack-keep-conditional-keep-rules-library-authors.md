---
title: "Jetpack Keep for library authors: conditional keep rules from annotations, tested with R8"
tags: [android, r8, gradle, kotlin]
---

If your library uses reflection, it has to ship keep rules. Otherwise R8 removes the code you reach by name, and your users' release builds break. Most libraries fix this with a hand-written rule like `-keep class com.example.Foo { <init>(); }`. That rule is unconditional. It keeps `Foo` in every app that depends on the library, including apps that never call the code that needs it.

**Jetpack Keep** (`androidx.annotation.keep`) handles this differently. You annotate the function that does the reflection, and a Gradle plugin turns the annotation into a *conditional* rule: keep the target only if R8 keeps the caller. The Android Developers Blog post "Ship smarter keep rules" (November 17, 2026) points library authors to it as one way to stop blocking app-level optimization.

The library is in alpha, and the docs mostly describe Android modules. This post looks at the case I could test end to end without an Android SDK: a **plain JVM library** (Kotlin, `java-library`). It's built with the real plugin and shrunk with the real R8. You'll see the rules the plugin generates, what R8 does with them in four scenarios, and one wiring problem in the documented JVM setup that breaks publishing.

## Versions used

| Component | Version |
|---|---|
| `androidx.annotation.keep:keep` and Gradle plugin `androidx.annotation.keep` | 1.0.0-alpha01 (released October 12, 2026) |
| Android Gradle plugin (on the build classpath only) | 9.5.3 |
| R8 | 9.5.29 (`com.android.tools:r8`, the version bundled in AGP 9.5.3's `builder` jar) |
| Kotlin Gradle plugin | 2.5.0 |
| Gradle | 9.9.4 |
| JDK | OpenJDK 21.0.13 |

I ran R8 from the command line in `--classfile` mode and executed the output on the JVM. I didn't build an APK, run on a device, or apply AGP to any module. Android modules don't need the extra wiring described below, according to the docs, but I didn't test them.

## Background: why unconditional rules hurt

A consumer keep rule ships inside your AAR or JAR, and R8 applies it to every app that depends on your library. The "Optimization for library authors" guide says libraries "must not include broad keep rules". It also recommends codegen over reflection and asks you to keep only specific reflection targets. The November blog post makes the same argument. R8 can only optimize within the keep rules it gets, and those include every library's consumer rules.

But even a narrow rule can cost something. Picture a telemetry library whose optional exporters live in separate artifacts and are loaded by class name. A rule like `-keep class com.example.telemetry.otlp.OtlpExporter { <init>(); }` is narrow. It's still unconditional: an app that ships the OTLP artifact but never touches telemetry keeps the exporter anyway.

ProGuard syntax has a way to express "only if": `-if <condition> -keep <target>`. Jetpack Keep writes those `-if` rules for you, based on where the annotation sits.

## How it works

The library has four annotations:

- `@UsesReflectionToConstruct`: your code calls a constructor reflectively. Its KDoc says it is a convenience for `@UsesReflectionToAccessMethod(methodName = "<init>")`.
- `@UsesReflectionToAccessMethod` and `@UsesReflectionToAccessField`: reflective method calls and field access.
- `@UnconditionallyKeep`: for code called from outside your Kotlin or Java code, such as JNI. As the name says, it generates an unconditional rule.

The `@UsesReflection*` annotations name the target with either `classConstant` (a `KClass`, checked by the compiler) or `className` (a string, for classes that aren't on your compile classpath). They're repeatable. `parameterTypes = []` means "only the no-argument overload". If you leave `parameterTypes` out, every overload is kept. The annotations have `BINARY` retention, so they stay in the class files where the plugin can read them, but they aren't visible to reflection at runtime.

At build time, the plugin reads the annotations from the module's compiled classes. For an Android app module, it passes the generated rules straight to R8 (`<variant>ExtractKeepRules`). For an Android library, it appends them to the AAR's `proguard.txt`. For a JVM library, it gives you a task that writes a copy of the JAR with the rules inside. The docs say all of this needs AGP 8.7 or higher, and that the plugin "relies on AGP classes that it doesn't bundle", so you declare it next to AGP in the root build file even for a JVM-only module.

## The example library

Here is the telemetry library. It tries a list of optional exporters, and uses the first one it finds on the classpath:

```kotlin
package com.example.telemetry

import androidx.annotation.keep.UsesReflectionToConstruct

interface Exporter {
    fun export(event: String): String
}

object Telemetry {
    // Exporters ship in optional artifacts, so this module can't
    // reference them at compile time. Use the first one on the classpath.
    private val exporterClassNames = listOf(
        "com.example.telemetry.otlp.OtlpExporter",
        "com.example.telemetry.zipkin.ZipkinExporter",
    )

    @UsesReflectionToConstruct(
        className = "com.example.telemetry.otlp.OtlpExporter",
        parameterTypes = [],
    )
    @UsesReflectionToConstruct(
        className = "com.example.telemetry.zipkin.ZipkinExporter",
        parameterTypes = [],
    )
    fun loadExporter(): Exporter? =
        exporterClassNames.firstNotNullOfOrNull { name ->
            try {
                Class.forName(name).getDeclaredConstructor().newInstance() as Exporter
            } catch (e: ClassNotFoundException) {
                null
            }
        }
}
```

The class names come from a list on purpose. In my first version I wrote `Class.forName("com.example.telemetry.otlp.OtlpExporter")` with a string literal. R8 9.5.29 handled that call with no rules at all: it kept the exporter, renamed it, and the app still worked. A loop over a list is opaque to R8, and it's the kind of reflection that clearly needs a rule. Even for the literal case, the keep-rules best-practices page says to maintain rules for everything accessed by reflection, "even if such items are retained by R8 without explicit keep rules", because a future change could stop R8 from retaining them.

## Wiring a JVM library

The root `build.gradle.kts` declares the plugin next to AGP without applying it:

```kotlin
plugins {
    id("com.android.application") version "9.5.3" apply false
    id("org.jetbrains.kotlin.jvm") version "2.5.0" apply false
    id("androidx.annotation.keep") version "1.0.0-alpha01" apply false
}
```

The library module follows the docs' "Configure JVM libraries" section, with one change, marked below:

```kotlin
plugins {
    id("java-library")
    id("org.jetbrains.kotlin.jvm")
    id("androidx.annotation.keep")
}

val jarTask = tasks.named<Jar>("jar")

val keepRulesJarTask = annotationKeep.registerJavaArchiveTransform(
    taskName = "keepRulesJar",
    input = jarTask.flatMap { it.archiveFile },
    fileName = jarTask.flatMap { it.archiveFileName }.map { it.replace(".jar", "-keep-rules.jar") },
)

configurations.configureEach {
    if (name == "apiElements" || name == "runtimeElements") {
        outgoing.artifacts.clear() // not in the docs; see below
        outgoing.artifact(keepRulesJarTask.flatMap { it.outputJar })
    }
}

dependencies {
    implementation("androidx.annotation.keep:keep:1.0.0-alpha01")
}
```

Running `./gradlew :telemetry:keepRulesJar` produced a JAR with the same classes plus `META-INF/com.android.tools/r8/proguard.txt`. I've left out the two rules for `ZipkinExporter`, which have the same shape:

```text
#################################################################
#   Rules generated from androidx.annotation.keep annotations   #
#################################################################
# context: Lcom/example/telemetry/Telemetry;loadExporter()Lcom/example/telemetry/Exporter;
-if class com.example.telemetry.Telemetry { com.example.telemetry.Exporter loadExporter(); } -keepclasseswithmembers,allowaccessmodification class ** extends com.example.telemetry.otlp.OtlpExporter { void <init>(); }
# context: Lcom/example/telemetry/Telemetry;loadExporter()Lcom/example/telemetry/Exporter;
-if class com.example.telemetry.Telemetry { com.example.telemetry.Exporter loadExporter(); } -keepclasseswithmembers,allowaccessmodification class com.example.telemetry.otlp.OtlpExporter { void <init>(); }
```

Three things stand out:

- **The condition is the annotated method itself.** If R8 doesn't keep `Telemetry.loadExporter()` alive, neither rule fires.
- **Subclasses are covered.** Each annotation produces a second rule for `** extends OtlpExporter`, which matches the docs' warning that rules cover "the class that you specify and in its subclasses or interface implementations".
- **Only the no-arg constructor is kept**, because of `parameterTypes = []`. `allowaccessmodification` here is a modifier on these rules. It isn't the global `-allowaccessmodification` option that the library guide tells you not to ship.

The rules go only into the R8-specific directory (`META-INF/com.android.tools/r8/`), not the legacy `META-INF/proguard/`. According to the library guide, AGP reads the targeted directory when it's present. A consumer still running ProGuard wouldn't see these rules. I didn't test that case.

### The publishing problem with the documented snippet

The docs' snippet calls `outgoing.artifact(...)` but never removes the original JAR, so the variant ends up with **two** artifacts. I saw this in two places:

- A consuming project's `runtimeClasspath` resolved both `telemetry.jar` and `telemetry-keep-rules.jar`. Giving both to R8 failed with `Type com.example.telemetry.Exporter is defined multiple times`.
- `maven-publish` refused to publish: `Invalid publication 'lib': multiple artifacts with the identical extension and classifier ('jar', 'null').`

Adding `outgoing.artifacts.clear()` before registering the transformed JAR fixed both. The consumer then resolved only `telemetry-1.0.0-keep-rules.jar`, and the published `telemetry-1.0.0.jar` contained the rules file. The official sample project's README uses the same add-only pattern, so check your resolved classpath and your published artifact. This is my workaround, not an official recommendation. A later alpha may change the API.

## What R8 does with the rules

I built three tiny consumer "apps", each a `main` function. `app-a` calls `Telemetry.loadExporter()`. `app-b` depends on the library but never calls it. `app-c` calls an `ExporterFactory`, shown in the next section. Each was shrunk with R8 along with the library JAR and `telemetry-otlp.jar`:

```bash
java -cp r8-9.5.29.jar com.android.tools.r8.R8 --release --classfile \
  --lib "$JAVA_HOME" \
  --classpath kotlin-stdlib-2.5.0.jar --classpath annotations-13.0.jar \
  --classpath keep-jvm-1.0.0-alpha01.jar \
  --pg-conf main.pro \
  --output out.jar \
  app-a.jar telemetry-1.0.0-keep-rules.jar telemetry-otlp.jar

java -cp out.jar:kotlin-stdlib-2.5.0.jar com.example.app.MainKt
```

`main.pro` only keeps `com.example.app.MainKt.main`. I didn't pass the generated rules with `--pg-conf`, because R8 picked them up from the input JAR's `META-INF/com.android.tools/r8/` directory on its own. Its "rule does not match anything" messages pointed at that path inside the JAR.

| Scenario | `OtlpExporter` in output? | Program output |
|---|---|---|
| `app-a`, library JAR **without** rules | No | `no exporter` |
| `app-a`, library JAR **with** generated rules | Yes | `otlp:app_start` |
| `app-b` (never calls telemetry), generated rules | No | `telemetry not used` |
| `app-b`, plain JAR + hand-written `-keep class ...OtlpExporter { <init>(); }` | Yes | `telemetry not used` |

The first row is the bug the rules exist to prevent, and it's a quiet one. The library catches `ClassNotFoundException`, so the shrunk app simply runs without telemetry. Nothing crashes, and nothing tells you.

Rows three and four are the point of conditional rules. With the generated rules, R8 removed the exporter from an app that never loads it. With the unconditional hand-written rule, it stayed. In this toy that's one class. In a real library it might be a whole optional integration and everything it references.

In row two, R8 still renamed the library's own classes (the output contained classes like `a/a` and `a/b`), but `OtlpExporter` kept its name because the rule doesn't allow obfuscation. `Class.forName` needs the original name, so that's correct.

## Targeting an interface instead

If the class name comes from app configuration at runtime, you can't name the class. You can only name a supertype:

```kotlin
package com.example.telemetry

import androidx.annotation.keep.UsesReflectionToConstruct

object ExporterFactory {
    // The class name comes from app configuration at runtime.
    @UsesReflectionToConstruct(classConstant = Exporter::class, parameterTypes = [])
    fun create(className: String): Exporter =
        Class.forName(className).getDeclaredConstructor().newInstance() as Exporter
}
```

The plugin generated:

```text
-if class com.example.telemetry.ExporterFactory { com.example.telemetry.Exporter create(java.lang.String); } -keepclasseswithmembers,allowaccessmodification class ** extends com.example.telemetry.Exporter { void <init>(); }
```

When `app-c` called `ExporterFactory.create("com.example.telemetry.otlp.OtlpExporter")`, the shrunk app printed `otlp:app_start`. With the plain JAR and no rules, it crashed with `java.lang.ClassNotFoundException: com.example.telemetry.otlp.OtlpExporter`. The trade-off is scope. This rule keeps the no-arg constructor of *every* `Exporter` implementation in the app, as long as `create` is reachable. That's why the docs say to target the most specific class you can.

## Trade-offs and limitations

- **Alpha.** The docs warn that a new version might generate rules that keep less code than before. The build would still succeed, but release builds could throw `ClassNotFoundException`. Compare the generated rules whenever you upgrade.
- **Annotation-driven reflection isn't supported yet.** Reflection that finds classes or members *by their annotations* isn't detected, and the docs say to keep writing rules for it.
- **The condition is only as good as your call graph.** A rule is conditional on the annotated method. If a public entry point that everyone calls (an `init()`, say) does the reflection, the rule fires in every app that calls it. Put the reflection in the narrowest function you can.
- **JVM libraries need manual wiring**, and as shown above, the documented wiring can leave two JARs in the variant.
- **Lint wasn't verified here.** The docs describe `ReflectionWithoutKeepAnnotations` and `MissingKeepAnnotationPlugin` lint checks, with automatic fixes. In 1.0.0-alpha01, the lint checks ship as `lint.jar` inside the Android artifact (`keep-android` AAR), not in `keep-jvm`. I added that `lint.jar` by hand to the JVM module, with the `com.android.lint` plugin applied. Lint listed both checks as loaded but reported nothing for an unannotated `Class.forName(...).getDeclaredConstructor().newInstance()`. I don't know whether that's a JVM-module limitation or a mistake in my setup, so don't rely on lint in JVM modules until you've checked it yourself.
- **Not a replacement for codegen.** The library guide still prefers code generation over reflection. Jetpack Keep makes the reflection you can't avoid cheaper. It doesn't make reflection free.

## Takeaways

- Jetpack Keep turns `@UsesReflection*` annotations into `-if ... -keep...` rules that are conditional on the annotated method. In my R8 9.5.29 runs, the target was kept when the caller was reachable and removed when it wasn't. An equivalent hand-written `-keep` rule kept it either way.
- Generated rules cover subclasses, and with `parameterTypes = []` only the no-arg constructor is kept. Target the most specific class you can.
- R8 can trace some reflection with constant strings by itself, so a simplified test can pass without any rules. Test with your real reflection pattern, and annotate it anyway.
- For JVM libraries, check that consumers resolve exactly one JAR and that publishing works. In my build, `outgoing.artifacts.clear()` was needed.
- Inspect `META-INF/com.android.tools/r8/proguard.txt` in what you ship, and run a shrunk test app in CI, especially while the library is in alpha.

## References

- Android Developers Blog, "Ship smarter keep rules: How library providers can unblock app-level DEX code optimization" (November 17, 2026): https://developer.android.com/blog/posts/ship-smarter-keep-rules-unblock-dex-optimization
- Android Developers, Generate keep rules from annotations (Jetpack Keep): https://developer.android.com/topic/performance/app-optimization/jetpack-keep-annotations
- Jetpack Keep release notes (1.0.0-alpha01, October 12, 2026): https://developer.android.com/jetpack/androidx/releases/annotation-keep
- Android Developers, Optimization for library authors: https://developer.android.com/topic/performance/app-optimization/library-optimization
- Android Developers, Keep rule best practices: https://developer.android.com/topic/performance/app-optimization/keep-rules-best-practices
- Jetpack Keep sample (README): https://github.com/android/performance-samples/tree/main/KeepAnnotationsSample
- Google Maven, `androidx.annotation.keep` group index: https://dl.google.com/android/maven2/androidx/annotation/keep/group-index.xml
- Google Maven, R8 9.5.29: https://dl.google.com/android/maven2/com/android/tools/r8/9.5.29/r8-9.5.29.jar
