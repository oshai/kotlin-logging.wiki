When using Kotlin logging with [JACOCO](https://github.com/jacoco/jacoco) coverage report tool you might see an uncalled line where the log is configured.

It is possible to exclude that from the report by adding an exclude configuration. Assuming your logger field name is called `log` this is the exclusion:

```
<exclude>**/*$log$*.class</exclude>
```

More details on those issues:

* https://github.com/MicroUtils/kotlin-logging/issues/68 
* https://github.com/jacoco/jacoco/issues/903