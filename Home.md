Welcome to the kotlin-logging wiki!

## Getting started

## Usage

The recommended usage is to have the `Companion` object extends `KLogging()` and using the `logger` member in the class like that:
```Kotlin
companion object: KLogging()
```
Then using the `logger`:
```Kotlin
logger.info("hello message")
```
For sequences that are expected to be frequently used prefer lazy evaluated messages:
```Kotlin
logger.debug{"lazy evaluated $hello message"}
```
(String is inside a method and gets evaluated only if debug log level is enabled at runtime)

In cases the `Companion` object already extending other class it is recommend to implement the `KLoggable` interface:
```Kotlin
companion object: Any(), KLoggable {
  override val logger = logger()
  ...
}
```

Other (less recommended) alternatives are:
```Kotlin
companion object: Any(), KLoggable by NamedKLogging("com.MyClass")
```
Or implementing it as a non static member:
```Kotlin
class ClassHasLogging: KLoggable {
    override val logger = logger()
    fun test() {
        logger.info{"hello message"}
    }
}
```