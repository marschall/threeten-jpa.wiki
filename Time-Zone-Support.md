Supporting time zones needs both database and driver support.

Databases that support `TIMESTAMP WITH TIME ZONE`:

 * Oracle
 * HSQL
 * H2
 * PostgreSQL
 * SQL Server

Unfortunately the driver situation is not perfect:

 * HSQL has a buggy implementations of JDBC 4.2 and therefore can't be supported.
 * SQL Server has a buggy implementations of JDBC 4.2 and therefore can't be supported, see [#6](https://github.com/Microsoft/mssql-jdbc/issues/6).
 * PostgreSQL converts to UTC when storing.
 * Oracle does not yet have a JDBC 4.2 driver and supports accessing time zones only through [proprietary APIs](https://docs.oracle.com/database/121/JAJDB/oracle/sql/TIMESTAMPTZ.html).

Databases that do *not* support `TIMESTAMP WITH TIME ZONE`:

 * DB2
 * Derby
 * Firebird
 * MySQL

This results in the following support matrix.

|             | Oracle                          | PostgreSQL                    | H2                            |
| ----------- | ------------------------------- | ----------------------------- | ----------------------------- |
| EclipseLink | threeten-jpa-oracle-eclipselink | :x:                           | :x:                           |
| Hibernate   | threeten-jpa-oracle-hibernate   | threeten-jpa-jdbc42-hibernate | threeten-jpa-jdbc42-hibernate |

## JDBC 4.2 and Hibernate (PostgreSQL or H2)

`threeten-jpa-jdbc42-hibernate` contains Hibernate user types which need to be used using `@Type`:

```java
@Entity
public class SampleEntity {

  @Column
  @Type(type = Jdbc42OffsetDateTimeType.NAME)
  private OffsetDateTime offsetDateTime;

}
```
### H2

 * `ZonedDateTime` is not supported, it is also not mentioned in the [JDBC 4.2 specification](http://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html).

### PostgreSQL

The following caveats currently apply:

 * requires driver 9.4.1208 or later.
 * `ZonedDateTime` is not supported, it is also not mentioned in the [JDBC 4.2 specification](http://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html).
 * `OffsetDateTime` is supported with the `TIMESTAMP WITH TIME ZONE` type, however all data is stored in UTC. Eg. when you store `2017-01-16T13:30:02.367+01:00` what is actually stored (and returned) is `2017-01-16T12:30:02.367Z`. This is a [limitation](https://www.postgresql.org/docs/current/static/datatype-datetime.html#AEN6182) of PostgreSQL. If you want to keep the information what the original time zone was you have to store it in an additional field. This can for example be achieved with a Hibernate UserType that operates on two columns.
 * `LocalTime` is limited seconds resolution, see [PR 691](https://github.com/pgjdbc/pgjdbc/pull/691)

### Oracle

Check out [Oracle Time Zone Support](Oracle-Time-Zone-Support)