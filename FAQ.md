## Why is Timestamp ↔ Instant no longer supported?

While SQL `TIMESTAMP` does not have a time zone Java `java.sql.Timestamp` has the JVM default time zone. Therefore the Timestamp ↔ Instant conversion also uses the JVM default time zone. This means that when a different JVM default time zone is used the same SQL `TIMESTAMP` value converts to a different `java.time.Instant` value.

## Why are VARCHAR conversions not supported?

[First normal form](https://en.wikipedia.org/wiki/First_normal_form)