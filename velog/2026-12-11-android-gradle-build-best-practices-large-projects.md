---
title: "대규모 Android 빌드 다루기: 구글의 대형 프로젝트 빌드 가이드 실전 정리"
tags: [android, gradle, agp, build-performance]
english_post: /blog/android-gradle-build-best-practices-large-projects/
---

빌드를 일부러 느리게 만드는 팀은 없다. 모듈 하나, `allprojects {}` 블록 하나, product flavor 하나씩 쌓이다 보면 어느새 그렇게 되어 있다. 모듈이 몇백 개쯤 되면 IDE sync에 몇 분이 걸리고, Gradle 데몬은 웬만한 노트북 메모리보다 많은 힙을 요구한다. 그런데 어느 빌드 스크립트의 어느 줄이 원인인지는 아무도 모른다.

그동안 Android 공식 문서는 이 문제에 대해 할 말이 별로 없었다. 그러다 2026년 12월 9일, Android Developers Blog에 "대형 프로젝트를 위한 opinionated 빌드 가이드"가 공개됐다. 새 문서 [Best practices for very large projects](https://developer.android.com/build/large-projects)와 함께 보는 샘플 저장소 [android/build-snippets](https://github.com/android/build-snippets)가 함께 나왔다. 글을 쓴 AndroidX 팀의 Aurimas Liutikas는 이 가이드가 커뮤니티의 실제 대형 프로젝트 경험에서 나왔다고 밝혔고, 기여자로 Faster Builds, LLC의 Tony Robalik 등을 언급했다. 빌드 속도 최적화, 의존성 해석 오류, AGP 트러블슈팅, Build Analyzer 문서도 이번에 함께 갱신됐다.

가이드에는 권장 사항이 13개 있다. 이 글에서는 빌드 구조를 실제로 바꾸는 항목 위주로 짚고, 샘플이 쓰는 버전 기준으로 코드를 보여 준다. 가이드를 그대로 따를 규칙이 아니라 출발점으로 봐야 하는 지점도 함께 정리한다.

## 이 글의 기준 버전

아래 코드는 가이드 본문과 `android/build-snippets` 저장소의 `best-practices` 프로젝트(오늘 기준)를 따른다. 샘플이 고정한 버전은 다음과 같다.

- **Gradle 9.5.1** (wrapper)
- **Android Gradle plugin 9.2.1** (build logic이 `com.android.tools.build:gradle-api`에 의존)
- **Kotlin 2.3.21**

현재 AGP stable은 9.5.x이고 Gradle 공식 문서는 9.9.x 기준이라, 샘플 버전이 약간 뒤처져 있다. 이 차이가 문제가 되는 곳은 한 군데다. Isolated Projects 속성 이름이 Gradle 9.7에서 바뀌었다(아래에서 다룬다). 코드는 AGP 9의 변경 사항 하나에도 기대고 있다. AGP 9부터 `CommonExtension`이 더 이상 제네릭 타입이 아니어서 타입 파라미터 없이 `CommonExtension`이라고만 쓴다. AGP 8.x였다면 `CommonExtension<*, *, *, *, *, *>`로 써야 한다.

## 1. 기본값이 꺼져 있는 Gradle 기능 켜기

Gradle의 성능 기능 상당수는 opt-in이다. Gradle이 직접 강제하지 않는 수준의 엄격함을 build logic에 요구하기 때문이다. 가이드가 권장하는 `gradle.properties`는 다음과 같다.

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

몇 가지는 맥락을 알고 써야 한다.

**JVM 인자.** 기본값은 `-Xmx512m "-XX:MaxMetaspaceSize=384m"`이다. `org.gradle.jvmargs`를 지정하면 이 기본값에 덧붙는 게 아니라 *통째로 대체*된다. 그래서 `-Xmx`만 쓰면 metaspace 상한이 사라지고, 가이드도 둘을 함께 지정한다. `8g`는 맞춰야 할 목표값이 아니다. 가이드의 기준은 빌드가 끝까지 돌면서 **GC에 쓰는 시간이 전체 빌드 시간의 5% 미만**이 되는 가장 작은 값을 고르는 것이다. `-XX:+HeapDumpOnOutOfMemoryError`를 켜 두면 데몬이 메모리 부족으로 죽었을 때 힙 덤프가 남는다. 이런 경우는 플러그인 메모리 누수가 원인일 때가 많다.

**Tooling API 병렬화.** `org.gradle.tooling.parallel`은 Android Studio sync가 쓰는 병렬 모델 빌드를 제어한다. Gradle 9.4에서 별도 스위치로 추가됐다. Gradle 성능 가이드는 이 값을 명시적으로 지정하라고 한다. `org.gradle.parallel`에서 기본값을 물려받는 방식은 deprecated다.

**CI의 configuration cache.** `org.gradle.configuration-cache.read-only=true`를 켜면 Gradle은 cache hit일 때만 configuration cache를 쓰고, miss일 때는 새 항목을 저장하지 않는다. 매번 버려지는 일회성 CI 머신에서는 저장 자체가 시간 낭비이기 때문이다. Gradle 문서가 짚는 주의점이 두 가지 있다. 첫째, read-only 모드는 incubating이다. 둘째, miss일 때 직렬화를 아예 건너뛰므로 build logic의 **configuration cache 위반을 잡아내지 못한다**. CI로 호환성을 지키고 있다면 기본 모드로 도는 CI job을 적어도 하나는 남겨 두자. 또 이 값을 저장소에 커밋된 `gradle.properties`에 넣으면, 개발자가 명령줄에서 따로 끄지 않는 한 로컬 빌드에서도 캐시가 저장되지 않는다. 보통은 CI에서만 `-D` 플래그로 넘기는 편이 안전하다.

**병렬 configuration cache.** `org.gradle.configuration-cache.parallel`은 캐시 항목을 병렬로 저장하고 읽는다. 이것도 incubating이다. Gradle 문서에 따르면 호환되지 않을 때 흔히 보이는 증상은 configuration 단계의 `ConcurrentModificationException`이다.

**Isolated Projects.** 가장 야심 찬 스위치다. 한 프로젝트의 build logic이 다른 프로젝트의 가변 상태에 손대지 못하게 막아서, Gradle이 프로젝트 configuration과 빌드 스크립트 컴파일을 병렬로 돌릴 수 있게 한다. Gradle 9.7에서 experimental에서 incubating으로 올라왔고, `org.gradle.isolated-projects`가 권장 속성 이름이 됐으며 `org.gradle.unsafe.*` 이름은 deprecated됐다. Android 가이드는 Isolated Projects가 병렬 configuration과 더 세밀한 캐싱을 켠다고 설명한다. 반면 현재 Gradle 문서는 더 조심스럽다. configuration 결과를 더 세밀하게 캐싱하는 것은 원리상 가능하지만 "아직 구현되지 않았다"고 적혀 있다. Isolated Projects를 켜도 Gradle은 여전히 모든 프로젝트를 configure하고 task 그래프도 순차적으로 만든다. configuration과 sync 시간이 실제로 줄어드는 것은 기대해도 되지만, configuration 단계가 아예 사라지지는 않는다.

참고로 샘플 저장소의 `gradle.properties`는 build cache, 병렬 실행, configuration cache, tooling 병렬화는 켜 두었지만 Isolated Projects는 켜지 않았고 `-Xmx2048m`을 쓴다. 가이드의 설정 블록은 금요일 오후에 복사해 붙일 설정이 아니다. 단계적으로 도달할 목표 상태로 보는 게 맞다.

## 2. 공통 설정을 타입 있는 convention plugin으로 옮기기

구조 측면의 핵심 조언은 루트에서 모듈을 설정하는 방식(`allprojects {}`, `subprojects {}`)을 그만두고 **convention plugin**을 쓰라는 것이다. convention plugin은 `com.android.application` 같은 생태계 플러그인을 우리 팀 방식으로 감싼 래퍼다. 가이드는 precompiled script plugin보다 Gradle의 typed *binary* plugin(Kotlin 클래스)을 분명히 선호한다. 로직이 커져도 구조를 잡고 디버깅하고 테스트하기가 더 쉽다는 이유에서다.

가이드는 이 방식을 "configuration inversion"이라고 부른다. 각 모듈은 여전히 개별적으로 설정되지만, 설정하는 코드는 공유된다. 각 프로젝트를 독립된 단위로 보는 Gradle의 모델과 맞아떨어지고, Isolated Projects도 이 구조여야 가능하다. `allprojects`와 `subprojects`는 그 계약을 깨고, 모듈 사이에 드러나지 않는 결합을 만든다.

`settings.gradle.kts`에서 included build를 `pluginManagement` *안에서* 연결하면 settings 플러그인도 그 빌드에서 가져올 수 있다.

```kotlin
// settings.gradle.kts
pluginManagement {
  includeBuild("build-logic")
}

plugins {
  id("com.example.settings")
}
```

build-logic 모듈은 플러그인을 등록하고 AGP API에 의존한다. 가이드는 여기에 Android Lint와 `androidx.lint:lint-gradle` 검사를 적용해서, 플러그인 코드의 Gradle 안티패턴을 잡아내도록 한다.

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

### settings 플러그인으로 클래스 로딩 한곳에 모으기

빌드 스크립트마다 따로 적용한 플러그인은 서로 다른 classloader에 로드될 수 있고, 그러면 원인을 찾기 힘든 클래스 가시성 오류가 난다. 모든 빌드 플러그인(AGP, Kotlin, KSP, Hilt, Foojay)에 의존하는 settings convention plugin을 settings 스크립트에 적용하면, 이 플러그인들이 settings classloader 한곳에서 한 번만 로드된다. settings 스크립트 자체도 "고칠 곳은 한 군데"라는 이점을 얻는다.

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

### 공통 Android 설정, 그리고 라이브러리 플러그인

앱과 라이브러리가 함께 쓰는 설정은 평범한 helper 클래스로 뺀다. AGP 9에서 `CommonExtension`이 제네릭이 아니게 되면서 코드가 단순해졌다.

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

아래 라이브러리 플러그인에는 가이드의 권장 사항 세 가지가 들어 있다. 프로젝트 경로에서 namespace 만들기, 공통 설정 적용, 그리고 **debug build type 끄기**(9번 권장 사항)다.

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

라이브러리에 debug와 release variant가 따로 필요한 경우는 드물다. debug를 끄면 라이브러리마다 sync와 빌드가 다뤄야 하는 variant 수가 줄어든다. 또 테스트도 실제로 배포하는 구성 그대로 돈다. `testBuildType = "release"`로 바꿔 두면 `./gradlew :lib:test`와 `:lib:connectedAndroidTest`가 계속 동작한다. 라이브러리가 더 이상 debug variant를 내놓지 않으므로, 앱의 debug 빌드는 release로 fallback하도록 설정해야 한다.

```kotlin
// inside AndroidAppConventionPlugin, configuring ApplicationExtension
buildTypes {
  debug {
    matchingFallbacks += "release"
  }
}
```

여기까지 하면 각 모듈의 빌드 스크립트는 `plugins { id("com.example.android-lib") }` 한 줄이면 충분해진다.

## 3. Android 모듈에 넣는 것 줄이기

권장 사항 가운데 몇 가지는 Gradle 설정이 아니라 모듈 그래프에 관한 것이다.

**비즈니스 로직은 순수 Kotlin/JVM 모듈에.** Android 모듈은 오버헤드가 훨씬 크다. 가이드는 클래스 하나짜리 라이브러리를 두 방식으로 빌드해 비교한다. Kotlin/JVM 모듈로는 task가 15개 안팎, Android 라이브러리로는 93개 안팎이다. Android 모듈은 JVM 모듈에 의존할 수 있지만 반대 방향은 안 된다. 이 방향을 지켜야 빠른 경로가 계속 빠르다.

**앱 모듈은 최소한으로.** 이상적으로는 DI 그래프를 만드는 `Application` 서브클래스 하나만 둔다. Hilt를 쓰면 `@HiltAndroidApp`이 application 모듈에 있어야 하므로 그 클래스는 남기고, 나머지는 모두 라이브러리로 옮긴다. 그래야 병렬로 빌드되고 따로 캐싱된다.

**product flavor 피하기.** IDE는 활성 variant만 인덱싱하기 때문에, flavor가 있으면 sync가 느려지고 variant를 넘나드는 리팩터링도 믿기 어려워진다. 가이드가 제시하는 대안은 타깃마다 application 모듈을 하나씩 두는 것이다(`app-fire`, `app-water`). 각 모듈은 app convention plugin을 적용하고 `applicationId`를 지정한 뒤 공통 `app-common` 라이브러리에 의존하는 몇 줄짜리 스크립트다. 원하는 "flavor"는 `./gradlew :app-fire:assemble`로 빌드한다.

**선택적 플러그인은 필요한 곳에만.** 가이드는 세 가지 방법을 보여 준다. 필요한 모듈에 직접 적용하기, 기능별 convention plugin으로 감싸기, 커스텀 extension에 opt-in 함수 노출하기(샘플의 `bestPractices { enableOptionalPlugin() }`)다. 그리고 Gradle의 실험적 기능인 **type-safe project accessor**는 피하라고 한다. 프로젝트를 추가하거나 삭제하거나 이름을 바꿀 때마다 빌드 스크립트가 다시 컴파일되기 때문이다.

## 4. 측정하고, 그다음 프로파일링

가이드의 마지막 부분은 얻은 성능을 유지하는 방법이다. 습관 세 가지를 권한다.

- **build logic에 대한 functional test**: `ProjectBuilder` 기반 단위 테스트보다 실제 Gradle 빌드를 돌리는 테스트를 쓴다. 플러그인 동작 대부분이 실행 시점의 Gradle API에 달려 있기 때문이다.
- **의존성 업데이트 자동화**: 가이드는 Renovate를 예로 들면서, 구글이 특정 도구를 보증하는 것은 아니라고 덧붙인다.
- **[Gradle Profiler](https://github.com/gradle/gradle-profiler)로 정기 벤치마크**

가이드의 시나리오는 모르는 사이에 느려지기 쉬운 경우들을 다룬다. 여기에는 configuration cache hit/miss 각각의 configuration 시간도 포함된다. 이 시간은 task를 실행하지 않는 `--dry-run`으로 잰다.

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

IDE sync도 `android-studio-sync` 시나리오와 `--studio-install-dir` 옵션으로 벤치마크할 수 있다. CI에서는 `GRADLE_PROFILER_OPTS`에 `-Dstudio.tests.headless=true`도 넣어야 해서, 가이드는 이 시나리오를 별도 파일로 분리한다.

벤치마크 수치가 나빠지면 `./gradlew build` 전체가 아니라 느린 task 하나를 골라 프로파일링한다. 가이드는 `jcmd`로 데몬에 Java Flight Recorder를 붙이는 방법을 소개한다.

```bash
jps                                    # find the GradleDaemon PID
jcmd <pid> JFR.start filename=dump.jfr
./gradlew :path:to:slowTask            # in a second terminal
jcmd <pid> JFR.stop                    # then open dump.jfr in your IDE
```

## 트레이드오프와 적용 시점

- **대부분은 규모의 문제다.** 모듈이 열 개 정도인 앱은 build cache, configuration cache, 병렬 실행만으로도 효과 대부분을 얻는다. flavor를 없애거나 앱 모듈을 쪼개는 것은 큰 리팩터링이고, 모듈이 수백 개는 되어야 본전을 뽑는다. 가이드가 대상으로 삼는 것도 그런 팀이다.
- **여러 스위치가 incubating이다.** Isolated Projects, 병렬 configuration cache, read-only 모드는 모두 Gradle 릴리스마다 바뀔 수 있고, 서드파티 플러그인이 아직 호환되지 않을 수도 있다. Gradle도 Isolated Projects를 시험할 때는 최신 Gradle, 최신 플러그인, 최신 IDE를 쓰라고 권한다.
- **flavor 금지와 라이브러리 debug 제거는 의견이다.** 가이드 스스로도 라이브러리에 build type별 리소스가 있는 경우 같은 예외를 인정한다. flavor가 시장별 코드처럼 실제 차이를 표현하고 있다면, 모듈별 구조로 바꿔도 복잡도가 사라지지 않는다. 모듈 그래프로 옮겨 갈 뿐이다.
- **적용 전후를 측정하자.** 가이드는 이런 변경으로 얼마나 빨라지는지 수치를 내놓지 않았고, 이 글도 마찬가지다. 내 빌드에 의미 있는 숫자는 Gradle Profiler로 잰 내 baseline뿐이다.

## 정리

- `org.gradle.jvmargs`에는 `-Xmx`와 `-XX:MaxMetaspaceSize`를 함께 지정하고, GC 시간이 빌드 시간의 5% 안팎을 넘지 않도록 힙 크기를 정한다.
- `org.gradle.tooling.parallel`은 명시적으로 지정하고, Gradle 9.7 이상에서는 deprecated된 `unsafe` 이름 대신 `org.gradle.isolated-projects`를 쓴다.
- `allprojects`/`subprojects`는 typed binary convention plugin으로 바꾸고, 모든 빌드 플러그인을 classloader 하나에 로드하는 settings 플러그인을 둔다.
- 로직은 Kotlin/JVM 모듈에 두고, 앱 모듈은 최소한으로 유지한다. 라이브러리의 debug variant를 끄는 것, flavor 대신 앱 모듈을 나누는 것도 검토할 만하다.
- 성능 퇴행은 Gradle Profiler 시나리오로 잡고, 원인은 느린 task 하나에 JFR을 붙여 찾는다.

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
