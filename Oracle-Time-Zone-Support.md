To use Time Zones with Oracle requires a bit more set up work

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

## Hibernate

`threeten-jpa-oracle-hibernate` contains Hibernate user types which need to be used using `@Type`:

```java
@Entity
public class SampleEntity {

  @Column
  @Type(type = OracleZonedDateTimeType.NAME)
  private ZonedDateTime onedDateTime;

  @Column
  @Type(type = OracleOffsetDateTimeType.NAME)
  private OffsetDateTime offsetDateTime;

}
```

Note the Oracle driver module has to be visible to the deployment (e.g [Class Loading in WildFly](https://docs.jboss.org/author/display/WFLY10/Class+Loading+in+WildFly)).

## JDBC 4.2 (Postgres or H2)

`threeten-jpa-jdbc42-hibernate` contains Hibernate user types which need to be used using `@Type`:

```java
@Entity
public class SampleEntity {

  @Column
  @Type(type = Jdbc42OffsetDateTimeType.NAME)
  private OffsetDateTime offsetDateTime;

}
```