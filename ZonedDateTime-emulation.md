A lot of JDBC drivers only support `OffsetDateTime` and not `ZonedDateTime`

[schema sample](https://github.com/marschall/threeten-jpa/blob/master/threeten-jpa-test/src/main/resources/postgres-schema.sql#L20)
[mapping example](https://github.com/marschall/threeten-jpa/blob/master/threeten-jpa-zoned-hibernate/src/test/java/com/github/marschall/threeten/jpa/zoned/hibernate/JavaTime42Zoned.java#L23)