To use Time Zones with Oracle requires a bit more set up work but provides the greatest flexibility

## EclipseLink

`threeten-jpa-oracle-eclipselink` contains JPA attribute converters which need to be listed in `persistence.xml`

```xml
<persistence-unit>
    …
    <class>com.github.marschall.threeten.jpa.oracle.OracleOffsetDateTimeConverter</class>
    <class>com.github.marschall.threeten.jpa.oracle.OracleZonedDateTimeConverter</class>
    …
</persistence-unit>
```

When using the `Oracle11` and `Oracle12` platforms instead of the generic `Oracle` platform and mapping `TIMESTAMP WITH TIME ZONE` to `java.sql.Timestamp` or `java.util.Calendar` in addition to `OffsetDateTime` or `ZonedDateTime` you'll be affected by [bug 511999](https://bugs.eclipse.org/bugs/show_bug.cgi?id=511999). As a work around we provided the following platforms:
 * com.github.marschall.threeten.jpa.oracle.PatchedOracle11Platform
 * com.github.marschall.threeten.jpa.oracle.PatchedOracle12Platform

## Hibernate

`threeten-jpa-oracle-hibernate` contains Hibernate user types which need to be used using `@Type`

```java
@Entity
public class SampleEntity {

  @Column
  @Type(type = OracleZonedDateTimeType.NAME)
  private ZonedDateTime zonedDateTime;

  @Column
  @Type(type = OracleOffsetDateTimeType.NAME)
  private OffsetDateTime offsetDateTime;

}
```

## Class Loading

Note the Oracle driver module has to be visible to the deployment (e.g [Class Loading in WildFly](https://docs.jboss.org/author/display/WFLY10/Class+Loading+in+WildFly)).