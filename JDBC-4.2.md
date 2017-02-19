If your driver supports JDBC 4.2 and you use Hibernate we strongly recommend using the UserTypes from the `threeten-jpa-jdbc42-hibernate` subproject instead of the ones from the `threeten-jpa` subproject or the out of the box functionality in Hibernate 5 for the following reasons:

 * Nano second resolution or the best resolution your database offers is supported for `java.sql.Time`.
 * Issues with timestamps not representable with the local time zone can be avoided. For example if you live in the time zone `Europe/Berlin` on `2017-03-26T02:00` the clocks switch to `2017-03-26T03:00` witch means that `2017-03-26T02:10` never exists. `java.sql.Timestamp` is bound to the JVM time zone so if that is `Europe/Berlin` as well no `java.sql.Timestamp` for `2017-03-26T02:10` can be created. If you're creating a `LocalDateTime` instance through a `java.sql.Timestamp` instance that limitation carries over.
  * Note that there are still unsolved issues around silent data truncation when switching from summer to winter time.
  * Note that we [advise against storing non-UTC timestamps](https://marschall.github.io/2015/09/24/utc-or-timestamp-with-time-zone.html) in `TIMESTAMP [ WITHOUT TIME ZONE ]` columns.

That assumes your database driver correctly implements JSR-310 support and does not convert through the `java.sql` types.

 * [MySQL 82964](https://bugs.mysql.com/bug.php?id=82964)