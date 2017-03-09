## Why is Timestamp ↔ Instant no longer supported?

While SQL `TIMESTAMP` does not have a time zone Java `java.sql.Timestamp` has the JVM default time zone.

## Why are VARCHAR conversions not supported?

[First normal form](https://en.wikipedia.org/wiki/First_normal_form)