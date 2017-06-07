A lot of JDBC drivers only support `OffsetDateTime` and not `ZonedDateTime`. However `ZonedDateTime` support can be emulated using a `TIMESTAMP WITH TIME ZONE` column holding the timestamp and a `VARCHAR` field holding the zone id.

The `threeten-jpa-zoned-hibernate` provides the `ZonedDateTimeType` Hibernate composite type which maps two such columns to a `ZonedDateTime` field. Note however that comparison operators are extremely limited and you'll likely have to use native SQL.

Have a look at the [schema sample](https://github.com/marschall/threeten-jpa/blob/master/threeten-jpa-test/src/main/resources/postgres-schema.sql#L20) and the 
[mapping example](https://github.com/marschall/threeten-jpa/blob/master/threeten-jpa-zoned-hibernate/src/test/java/com/github/marschall/threeten/jpa/zoned/hibernate/JavaTime42Zoned.java#L23) on how to use it.