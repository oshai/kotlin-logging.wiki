## Installation (`commonMain`)

In a Kotlin Multiplatform project, add `io.github.oshai:kotlin-logging` once in `commonMain` — Gradle automatically resolves the platform-specific artifact for each configured target:

```kotlin
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("io.github.oshai:kotlin-logging:8.0.7")
        }
    }
}
```

Or with a Gradle Version Catalog (`gradle/libs.versions.toml`):

```toml
[versions]
kotlin-logging = "8.0.7"

[libraries]
kotlin-logging = { module = "io.github.oshai:kotlin-logging", version.ref = "kotlin-logging" }
```

All published target artifacts can be browsed on [Maven Central](https://repo1.maven.org/maven2/io/github/oshai/).

## Supported Targets

`kotlin-logging` `8.x` publishes targets across the following Kotlin Multiplatform families:

* **JVM** (`jvm`) & **Android** (`androidTarget` — `release` & `debug` variants; defaults to SLF4J)
* **JavaScript** (`js` — Browser & Node.js)
* **WebAssembly** (`wasmJs` Browser & `wasmWasi` Node.js)
* **Linux** (`linuxX64`, `linuxArm64`) & **Windows** (`mingwX64`)
* **Apple / Darwin** (`macosArm64`, `macosX64`, `iosArm64`, `iosSimulatorArm64`, `iosX64`, `watchosArm32`, `watchosArm64`, `watchosDeviceArm64`, `watchosX64`, `watchosSimulatorArm64`, `tvosArm64`, `tvosX64`, `tvosSimulatorArm64` — backed by native Apple `os_log` via `DarwinLoggerFactory`)
* **Android Native** (`androidNativeArm32`, `androidNativeArm64`, `androidNativeX86`, `androidNativeX64`)

## Common Usage

Obtain a logger in `commonMain` using `KotlinLogging.logger {}` (or an explicit logger name):

```kotlin
import io.github.oshai.kotlinlogging.KotlinLogging

private val logger = KotlinLogging.logger {}
```

Log messages using lazy `{}` lambdas or the fluent `at<Level> { ... }` builder API:

```kotlin
logger.info { "Hello Multiplatform!" }
logger.error(exception) { "Operation failed" }
```

## Configuring Log Level (JS, Wasm, Linux, Windows, Android Native)

Targets backed by `DirectLoggerFactory` (the default on JavaScript, `wasmJs`, `wasmWasi`, Linux, Windows, and Android Native) configure log level, formatter, and appender via `KotlinLoggingConfiguration.direct` (accessible from `commonMain` since `8.0.0`):

```kotlin
import io.github.oshai.kotlinlogging.KotlinLoggingConfiguration
import io.github.oshai.kotlinlogging.Level

KotlinLoggingConfiguration.direct.logLevel = Level.DEBUG // default is Level.INFO
```

*(Note: In versions `5.x`–`7.x`, this was configured via `KotlinLoggingConfiguration.logLevel = Level.DEBUG`, which moved under `KotlinLoggingConfiguration.direct.logLevel` in `8.0.0`.)*

### Apple / Darwin (`os_log`)

Apple / Darwin targets use `DarwinLoggerFactory` (Apple Unified Logging `os_log`) by default, where filtering is managed by the OS logging subsystem (`Console.app` / `log stream`). In `darwinMain`, you can optionally customize `KotlinLoggingConfiguration.subsystem` and `KotlinLoggingConfiguration.category` (`AtomicReference<String?>`), or switch `KotlinLoggingConfiguration.loggerFactory = DirectLoggerFactory` to route output through `KotlinLoggingConfiguration.direct`.

### JavaScript Logger Name Delegation

In Kotlin/JS (`jsMain`), stack-trace-based name resolution behaves differently across browsers, Node.js, and bundlers. Inside classes in `jsMain`, you can also obtain a logger via property delegation:

```kotlin
class MyClass {
    private val logger by KotlinLogging.logger()
}
```

## Android Usage

For Android-only projects, depend on `io.github.oshai:kotlin-logging-android:8.0.7` (multiplatform projects resolve the Android variant automatically from `io.github.oshai:kotlin-logging:8.0.7`).

By default, `kotlin-logging-android` delegates to SLF4J. Because upstream `org.slf4j:slf4j-android` was not updated for SLF4J 2.x, you can either use [nomis/slf4j-android](https://github.com/nomis/slf4j-android) or enable native Android `android.util.Log` before initializing loggers:

```kotlin
import io.github.oshai.kotlinlogging.KotlinLogging

// Configure once at application startup before any logger is initialized:
System.setProperty("kotlin-logging-to-android-native", "true")

// Then obtain and use loggers as usual:
private val logger = KotlinLogging.logger {}
logger.info { "Logging via native android.util.Log" }
```

More details:
* [#359](https://github.com/oshai/kotlin-logging/issues/359#issue-1891057213)
* Example project: [kotlin-logging-example-android](https://github.com/MicroUtils/kotlin-logging-example-android)
