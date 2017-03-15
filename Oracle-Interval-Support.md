We also support mapping Oracle `INTERVAL` to the following types

| Oracle SQL              | Java SE 8   |
| ----------------------- | ----------- |
| INTERVAL YEAR TO MONTH  | Period      |
| INTERVAL DAY TO SECOND  | Duration    |

## EclipseLink

`threeten-jpa-oracle-eclipselink` contains JPA attribute converters which need to be listed in `persistence.xml`

```xml
<persistence-unit>
    …
    <class>com.github.marschall.threeten.jpa.oracle.OraclePeriodConverter</class>
    <class>com.github.marschall.threeten.jpa.oracle.OracleDurationConverter</class>
    …
</persistence-unit>
```

## Hibernate

`threeten-jpa-oracle-hibernate` contains Hibernate user types which need to be used using `@Type`

```java
@Entity
public class SampleEntity {

  @Column
  @Type(type = OracleDurationType.NAME)
  private Duration duration;

  @Column
  @Type(type = OraclePeriodType.NAME)
  private Period period;

}
```

## Class Loading

Note the Oracle driver module has to be visible to the deployment (e.g [Class Loading in WildFly](https://docs.jboss.org/author/display/WFLY10/Class+Loading+in+WildFly)).