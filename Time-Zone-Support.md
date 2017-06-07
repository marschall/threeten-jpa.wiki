Supporting time zones needs both database and driver support.

Databases that support `TIMESTAMP WITH TIME ZONE`:

 * Oracle
 * HSQL
 * H2
 * PostgreSQL
 * SQL Server

Unfortunately the driver situation is not perfect:

 * SQL Server has a buggy implementations of JDBC 4.2 and therefore can't be supported, see [#6](https://github.com/Microsoft/mssql-jdbc/issues/6).
 * PostgreSQL converts to UTC when storing.
 * Oracle has a [bug](https://support.oracle.com/epmos/faces/BugDisplay?id=25792016
) when retrieving a `ZonedDateTeime`, this can be worked by using [proprietary APIs](https://docs.oracle.com/database/122/JAJDB/oracle/sql/TIMESTAMPTZ.html).

Databases that do *not* support `TIMESTAMP WITH TIME ZONE`:

 * DB2
 * Derby
 * Firebird
 * MySQL

This results in the following support matrix.

|             | EclipseLink                     | Hibernate                     |
| ----------- | ------------------------------- | ----------------------------- |
| HSQLDB      | :x:                             | threeten-jpa-jdbc42-hibernate |
| H2          | threeten-jpa-h2-eclipselink     | threeten-jpa-jdbc42-hibernate |
| Oracle      | threeten-jpa-oracle-eclipselink | threeten-jpa-oracle-hibernate |
| PostgreSQL  | :x:                             | threeten-jpa-jdbc42-hibernate |
| SQL Server  | threeten-jpa-mssql-eclipselink  | threeten-jpa-mssql-hibernate  |


## JDBC 4.2 and Hibernate (PostgreSQL, H2, HSQLDB)

`threeten-jpa-jdbc42-hibernate` contains Hibernate user types which need to be used using `@Type`:

```java
@Entity
public class SampleEntity {

  @Column
  @Type(type = Jdbc42OffsetDateTimeType.NAME)
  private OffsetDateTime offsetDateTime;

}
```

Oracle is theoretically doable but suffers from a [bug](https://support.oracle.com/epmos/faces/BugDisplay?id=25792016
) when retrieving a `ZonedDateTeime`

## EclipseLink (H2 and SQL Sever)

The `threeten-jpa-h2-eclipselink` and `threeten-jpa-mssql-eclipselink` modules contain JPA attribute converters which need to be listed in `persistence.xml`:

```java
@Entity
public class SampleEntity {

  @Column
  private OffsetDateTime offsetDateTime;

}
```

## Limitations


### HSQLDB

The following limitations currently apply:

 * `ZonedDateTime` is not supported, it is also not mentioned in the [JDBC 4.2 specification](http://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html).
 * 2.4.1 or later is needed

### H2

The following limitations currently apply:

 * `ZonedDateTime` is not supported, it is also not mentioned in the [JDBC 4.2 specification](http://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html).
 * 1.4.195 or later is recommended

### SQL Server

The following limitations currently apply:

 * `ZonedDateTime` is not supported, it is also not mentioned in the [JDBC 4.2 specification](http://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html).
 * Only timestamps in the Gregorian calendar work, timestamps in the Julian calendar do not work.

### PostgreSQL

The following limitations currently apply:

 * requires driver 9.4.1208 or later.
 * `ZonedDateTime` is not supported, it is also not mentioned in the [JDBC 4.2 specification](http://download.oracle.com/otndocs/jcp/jdbc-4_2-mrel2-spec/index.html).
 * `OffsetDateTime` is supported with the `TIMESTAMP WITH TIME ZONE` type, however all data is stored in UTC. Eg. when you store `2017-01-16T13:30:02.367+01:00` what is actually stored (and returned) is `2017-01-16T12:30:02.367Z`. This is a [limitation](https://www.postgresql.org/docs/current/static/datatype-datetime.html#AEN6247) of PostgreSQL. If you want to keep the information what the original time zone was you have to store it in an additional field. This can for example be achieved with a Hibernate UserType that operates on two columns.

### Oracle

Check out [Oracle Time Zone Support](Oracle-Time-Zone-Support)


### ZonedDateTime emulation

For databases that support only `OffsetDateTime` there is limited support for [ZonedDateTime emulation](ZonedDateTime-emulation)