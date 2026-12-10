---
title: "Scaling Android builds: a practical reading of Google's large-project build guidance"
tags: [android, gradle, agp, build-performance]
---

Most Android teams don't decide to have a slow build. It happens one module, one `allprojects {}` block and one product flavor at a time. By the time a project has a few hundred modules, IDE sync takes minutes, the Gradle daemon needs more memory than some laptops have, and nobody is sure which line in which build script is responsible.

For years the official Android docs said little about this. That changed on December 9, 2026, when the Android Developers Blog announced "opinionated build guidance for large projects": a new page, [Best practices for very large projects](https://developer.android.com/build/large-projects), plus a companion sample, [android/build-snippets](https://github.com/android/build-snippets). The post, written by Aurimas Liutikas from the AndroidX team, says the guidance comes from real large projects in the community and credits Tony Robalik of Faster Builds, LLC among the contributors. The same release refreshed the pages on build speed, dependency resolution errors, AGP troubleshooting and Build Analyzer.

The guide has thirteen recommendations. This post goes through the ones that change how you structure a build, shows the code against the versions the sample actually uses, and points out where the guide is a starting point rather than a rule.

## Versions used in this post

The code below follows the guide and the `best-practices` project in `android/build-snippets` as of today. That sample pins:

- **Gradle 9.5.1** (wrapper)
- **Android Gradle plugin 9.2.1** (the build logic depends on `com.android.tools.build:gradle-api`)
- **Kotlin 2.3.21**

The current stable AGP is 9.5.x and the current Gradle docs are for 9.9.x, so the sample is a little behind. That matters in one place: the property name for Isolated Projects changed in Gradle 9.7 (more on that below). The code also relies on an AGP 9 change: `CommonExtension` is no longer a generic type, so `CommonExtension` appears without type parameters. On AGP 8.x you would have to write `CommonExtension<*, *, *, *, *, *>`.

## 1. Turn on the Gradle features that are off by default

Gradle ships several performance features as opt-in because they expect more discipline from your build logic than Gradle enforces. The guide's recommended `gradle.properties`:

```properties
# Set JVM args
org.gradle.jvmargs=-Xmx8g -XX:MaxMetaspaceSize=1g -Dfile.encoding=UTF-8 -XX:+HeapDumpOnOutOfMemoryError

# Enable the build cache
org.gradle.caching=true

# Parallel task execution
org.gradle.parallel=true
# Parallel model building for IDE sync
org.gradle.tooling.parallel=true

# Configuration Cache
org.gradle.configuration-cache=true
org.gradle.configuration-cache.parallel=true
# Consider adding this for ephemeral CI builds
org.gradle.configuration-cache.read-only=true

# Isolated Projects
# Gradle <9.7
org.gradle.unsafe.isolated-projects=true
# Gradle 9.7+
org.gradle.isolated-projects=true
```

A few of these need context.

**JVM arguments.** The default is `-Xmx512m "-XX:MaxMetaspaceSize=384m"`. Setting `org.gradle.jvmargs` *replaces* those defaults instead of adding to them, so if you only set `-Xmx` you lose the metaspace cap. That's why the guide sets both. The `8g` figure is not a target. The guide's rule is to pick the smallest heap that lets the build finish while spending **less than 5% of total build time in garbage collection**. `-XX:+HeapDumpOnOutOfMemoryError` gives you a heap dump to investigate if the daemon runs out of memory, which is often a sign of a leak in a plugin.

**Tooling API parallelism.** `org.gradle.tooling.parallel` controls parallel model building, which is what Android Studio's sync uses. Gradle 9.4 added it as a separate switch. The Gradle performance guide says to set it explicitly, because relying on the default that it inherits from `org.gradle.parallel` is deprecated.

**Configuration cache on CI.** `org.gradle.configuration-cache.read-only=true` makes Gradle use the configuration cache only on a hit and skip writing entries on a miss. On an ephemeral CI machine the entry would be thrown away anyway, so writing it is wasted time. Two caveats from the Gradle docs. First, the read-only mode is incubating. Second, on a miss it skips serialization entirely, so it **won't catch configuration-cache violations** in your build logic. Keep at least one CI job in the default mode if you rely on CI to keep the build compatible. Also note that if you put it in the checked-in `gradle.properties`, developers' local builds will never write the cache unless they override it on the command line. A CI-only `-D` flag is usually the safer place.

**Parallel configuration cache.** `org.gradle.configuration-cache.parallel` stores and loads cache entries in parallel. It is incubating too. Gradle warns that a common sign of incompatibility is a `ConcurrentModificationException` during configuration.

**Isolated Projects.** This is the most ambitious switch. It prevents build logic in one project from reaching into another project's mutable state, which lets Gradle configure projects (and compile their build scripts) in parallel. In Gradle 9.7 the feature moved from experimental to incubating, `org.gradle.isolated-projects` became the preferred property name, and the `org.gradle.unsafe.*` name was deprecated. The Android guide says Isolated Projects enables parallel configuration and finer-grained caching. The current Gradle page is more cautious: finer-grained caching of configuration results is possible in principle but "not yet implemented." Even with Isolated Projects, Gradle still configures every project and still builds the task graph sequentially. Expect real gains in configuration and sync time, not a no-op configuration phase.

The sample repo's own `gradle.properties` turns on caching, parallel execution, the configuration cache and tooling parallelism, but not Isolated Projects, and it uses `-Xmx2048m`. Treat the guide's block as a target state that you reach step by step, not something to paste in on a Friday.

## 2. Move shared configuration into typed convention plugins

The core structural advice is to stop configuring modules from the root (`allprojects {}`, `subprojects {}`) and to write **convention plugins**: your team's wrappers around ecosystem plugins such as `com.android.application`. The guide explicitly prefers Gradle's typed *binary* plugins (Kotlin classes) over precompiled script plugins, because they are easier to structure, debug and test as the logic grows.

The guide calls the pattern "configuration inversion". Each module is still configured on its own, but by shared code. This matches Gradle's model of each project as an isolated unit, and it is what makes Isolated Projects possible. `allprojects` and `subprojects` break that contract and add hidden coupling between modules.

Wire an included build into `settings.gradle.kts` *inside* `pluginManagement`, so it can also provide settings plugins:

```kotlin
// settings.gradle.kts
pluginManagement {
  includeBuild("build-logic")
}

plugins {
  id("com.example.settings")
}
```

The build-logic module registers the plugins and depends on the AGP API. The guide also applies Android Lint with `androidx.lint:lint-gradle` checks, which flag Gradle anti-patterns in your plugin code:

```kotlin
// build-logic/conventions/build.gradle.kts
plugins {
  id("java-gradle-plugin")
  alias(libs.plugins.kotlin.jvm)
  alias(libs.plugins.android.lint)
}

gradlePlugin {
  plugins {
    register("com.example.android-app") {
      implementationClass = "com.example.AndroidAppConventionPlugin"
    }
    register("com.example.android-lib") {
      implementationClass = "com.example.AndroidLibConventionPlugin"
    }
    register("com.example.settings") {
      implementationClass = "com.example.SettingsConventionPlugin"
    }
  }
}

dependencies {
  implementation(libs.agp) // com.android.tools.build:gradle-api
  implementation(libs.foojay)
  lintChecks(libs.androidx.lint.gradle)
}
```

### A settings plugin centralizes class loading

Plugins applied in different build scripts can end up in different classloaders, which causes hard-to-debug class visibility errors. Applying a settings convention plugin that depends on *all* your build plugins (AGP, Kotlin, KSP, Hilt, Foojay) loads them once, in the settings classloader. It also gives the settings script the same "one place to change it" benefit:

```kotlin
// build-logic/conventions/src/main/kotlin/com/example/SettingsConventionPlugin.kt
package com.example

import org.gradle.api.Plugin
import org.gradle.api.initialization.Settings
import org.gradle.api.initialization.resolve.RepositoriesMode

abstract class SettingsConventionPlugin : Plugin<Settings> {
  override fun apply(target: Settings): Unit = target.run {
    pluginManager.apply("org.gradle.toolchains.foojay-resolver-convention")

    dependencyResolutionManagement.run {
      repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
      repositories.run {
        google()
        mavenCentral()
      }
    }
  }
}
```

### Shared Android config, then a library plugin

Configuration common to apps and libraries goes into a plain helper class. With AGP 9's non-generic `CommonExtension` this is simple:

```kotlin
// build-logic/conventions/src/main/kotlin/com/example/internal/CommonConfiguration.kt
package com.example.internal

import com.android.build.api.dsl.CommonExtension
import org.gradle.api.JavaVersion

internal class CommonConfiguration(
  private val commonExtension: CommonExtension,
) {
  fun configure(): Unit = commonExtension.run {
    compileSdk {
      version = release(36) {
        minorApiLevel = 1
      }
    }
    defaultConfig.run {
      minSdk = 24
    }
    compileOptions.run {
      sourceCompatibility = JavaVersion.VERSION_11
      targetCompatibility = JavaVersion.VERSION_11
    }
  }
}
```

The library plugin below combines three of the guide's recommendations: a namespace derived from the project path, the shared configuration, and **turning off the debug build type** (recommendation 9):

```kotlin
// build-logic/conventions/src/main/kotlin/com/example/AndroidLibConventionPlugin.kt
package com.example

import com.android.build.api.dsl.LibraryExtension
import com.android.build.api.variant.LibraryAndroidComponentsExtension
import com.example.internal.CommonConfiguration
import org.gradle.api.Plugin
import org.gradle.api.Project

abstract class AndroidLibConventionPlugin : Plugin<Project> {
  override fun apply(target: Project): Unit = target.run {
    pluginManager.apply("com.android.library")

    // ":core:utils" -> "com.example.core.utils"
    val libNamespace = "com.example${path.replace(':', '.')}"

    extensions.configure(LibraryExtension::class.java) { android ->
      with(android) {
        CommonConfiguration(android).configure()
        namespace = libNamespace
        testBuildType = "release"
        defaultConfig {
          consumerProguardFiles("consumer-rules.pro")
        }
      }
    }

    extensions.configure(LibraryAndroidComponentsExtension::class.java) { androidComponents ->
      val selector = androidComponents.selector().withBuildType("debug")
      androidComponents.beforeVariants(selector) { builder -> builder.enable = false }
    }
  }
}
```

Libraries rarely need separate debug and release variants. Removing debug cuts the number of variants each library contributes to sync and builds, and it means tests run against the configuration you ship. `testBuildType = "release"` keeps `./gradlew :lib:test` and `:lib:connectedAndroidTest` working. Because libraries no longer publish a debug variant, the app's debug build has to fall back to release:

```kotlin
// inside AndroidAppConventionPlugin, configuring ApplicationExtension
buildTypes {
  debug {
    matchingFallbacks += "release"
  }
}
```

After this, a module's build script can be just `plugins { id("com.example.android-lib") }`.

## 3. Put fewer things in Android modules

Three of the recommendations are about the module graph rather than Gradle settings.

**Use plain Kotlin/JVM modules for business logic.** Android modules carry far more overhead. The guide's example compiles the same one-class library both ways: about 15 tasks as a Kotlin/JVM module, about 93 as an Android library. Android modules can depend on JVM modules, never the reverse, so keeping that direction is what keeps the fast path fast.

**Keep the app module minimal.** Ideally it holds only the `Application` subclass that builds the DI graph. With Hilt, `@HiltAndroidApp` has to live in the application module, so that class stays there and everything else moves into libraries that can build in parallel and be cached separately.

**Avoid product flavors.** The IDE indexes only the active variant, so flavors slow down sync and make cross-variant refactoring unreliable. The guide's alternative is one application module per target (`app-fire`, `app-water`), each a few lines applying the app convention plugin, setting its `applicationId` and depending on a shared `app-common` library. You build a "flavor" with `./gradlew :app-fire:assemble`.

**Apply optional plugins selectively.** The guide shows three ways to do this: apply the plugin directly in the modules that need it, wrap it in a feature convention plugin, or expose an opt-in function on a custom extension (the sample's `bestPractices { enableOptionalPlugin() }`). It also recommends avoiding Gradle's experimental **type-safe project accessors**, because adding, removing or renaming projects forces build scripts to recompile.

## 4. Measure, then profile

The last part of the guide is about keeping the gains. It recommends three habits:

- **Functional tests for build logic** that run real Gradle builds, rather than unit tests built on `ProjectBuilder`, because most plugin behavior depends on the Gradle API at run time.
- **Automated dependency updates** (the guide names Renovate as an example and notes that Google doesn't endorse a specific tool).
- **Scheduled benchmarks with [Gradle Profiler](https://github.com/gradle/gradle-profiler).**

The guide's scenarios cover the cases that tend to regress quietly. That includes configuration time with and without a configuration-cache hit, which you measure with `--dry-run` so that no tasks execute:

```text
// benchmark.scenarios
cleanBuild {
  tasks = [":app:assembleDebug"]
  cleanup-tasks = ["clean"]
}

abiChange {
  tasks = [":app:assembleDebug"]
  apply-abi-change-to = "utils/src/main/kotlin/com/example/utils/UtilUsedEverywhere.kt"
}

configurationCache {
  tasks = [":app:assembleDebug"]
  gradle-args = ["--dry-run"]
}

configurationCacheMiss {
  tasks = [":app:assembleDebug"]
  gradle-args = ["--dry-run"]
  clear-configuration-cache-state-before = BUILD
}
```

```bash
gradle-profiler --benchmark --project-dir . --scenario-file benchmark.scenarios
```

IDE sync can be benchmarked too, using an `android-studio-sync` scenario and `--studio-install-dir`. On CI that also needs `-Dstudio.tests.headless=true` in `GRADLE_PROFILER_OPTS`, so the guide keeps it in a separate scenarios file.

When a benchmark regresses, profile one task, not `./gradlew build`. The guide's method uses Java Flight Recorder through `jcmd` against the daemon:

```bash
jps                                    # find the GradleDaemon PID
jcmd <pid> JFR.start filename=dump.jfr
./gradlew :path:to:slowTask            # in a second terminal
jcmd <pid> JFR.stop                    # then open dump.jfr in your IDE
```

## Trade-offs and when to apply this

- **Most of it is about scale.** A ten-module app gets most of the benefit from the build cache, configuration cache and parallel execution. Dropping product flavors or splitting the app module is a big refactor that pays off at hundreds of modules, which is the audience the guide names.
- **Several switches are incubating.** Isolated Projects, the parallel configuration cache and read-only mode can all change between Gradle releases, and third-party plugins may not be compatible yet. Gradle's own advice is to use the latest Gradle, plugins and IDE when trying Isolated Projects.
- **No flavors and no debug libraries are opinions.** The guide itself allows exceptions, for example build-type-specific resources in a library. If flavors model something real, such as per-market code, the per-module approach moves that complexity into the module graph rather than removing it.
- **Measure before and after.** The guide doesn't publish speedup numbers for these changes, and neither does this post. Your Gradle Profiler baseline is the only number that applies to your build.

## Takeaways

- Set both `-Xmx` and `-XX:MaxMetaspaceSize` in `org.gradle.jvmargs`, and size the heap so GC stays under about 5% of build time.
- Set `org.gradle.tooling.parallel` explicitly, and on Gradle 9.7+ use `org.gradle.isolated-projects`, not the deprecated `unsafe` name.
- Replace `allprojects`/`subprojects` with typed binary convention plugins plus a settings plugin that loads all build plugins in one classloader.
- Prefer Kotlin/JVM modules for logic, keep the app module minimal, and consider dropping debug variants in libraries and flavors in favor of app modules.
- Use Gradle Profiler scenarios to catch regressions, and JFR on a single slow task to find their cause.

## References

- Android Developers Blog, "Opinionated Build Guidance for Large Projects" (Dec 9, 2026): https://developer.android.com/blog/posts/opinionated-build-guidance-for-large-projects
- Best practices for very large projects: https://developer.android.com/build/large-projects
- Companion sample, android/build-snippets: https://github.com/android/build-snippets
- AGP 9.0.0 release notes (non-parameterized `CommonExtension`, `beforeVariants`): https://developer.android.com/build/releases/agp-9-0-0-release-notes
- Optimize your build speed: https://developer.android.com/build/optimize-your-build
- Gradle, Isolated Projects: https://docs.gradle.org/current/userguide/isolated_projects.html
- Gradle, Enabling and configuring the Configuration Cache: https://docs.gradle.org/current/userguide/configuration_cache_enabling.html
- Gradle, Improve the performance of Gradle builds (`org.gradle.tooling.parallel`): https://docs.gradle.org/current/userguide/performance.html
- Gradle issue #19750 (jvmargs replace defaults): https://github.com/gradle/gradle/issues/19750
- Gradle Profiler: https://github.com/gradle/gradle-profiler
