If your driver supports JDBC 4.2 and you use we strongly recommend using the UserTypes from the `threeten-jpa-jdbc42-hibernate` subproject instead of the ones from the `threeten-jpa` subproject or the out of the box functionality in Hibernate 5.

 * nano second resolution is supported for `java.sql.Time` or the best resolution your database supports

That assumes your database driver correctly implements JSR-310 support and does not convert through the `java.sql` types.

 * [MySQL 82964](https://bugs.mysql.com/bug.php?id=82964)