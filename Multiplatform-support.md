## Modules
kotlin-logging composed of 3 modules:

* Common - artifact id: `kotlin-logging-common`
* JVM - artifact id: `kotlin-logging`
* JS - artifact id: `kotlin-logging-js`

In order to include in gradle build file add the following dependency:
```gradle
compile 'io.github.microutils:<artifact id>:<version>'
```

**A Note on Kotlin Native support:**  
Experimental support for `linux x64` exists, but artifacts are not published yet.  
To track the status see [#45](https://github.com/MicroUtils/kotlin-logging/issues/45). 

## Common usage
Obtaining a logger is supported only by a field (no inheritance at the moment):
```kotlin
private val logger = KotlinLogging.logger {}
```
`KLogger` log messages support only lazy methods messages such as:
```kotlin
logger.info { "Hello World!" }
```

## JS usage
All common interfaces and methods are supported.  
In addition, in order to define log level set field `KotlinLoggingConfiguration.LOG_LEVEL` during startup.  
For example:
```kotlin
KotlinLoggingConfiguration.LOG_LEVEL = KotlinLoggingLevel.DEBUG
```
* Default level is `INFO`
