This page tracks all available AR-JDBC configuration options, accepted system properties as well as Java driver specifics.

* [Database Config](#database-config)
* [System Properties](#system-properties)
* [Driver Specifics](#driver-specifics)

<a name="database-config">
## Database Config

It's much preferred to not change anything about your *database.yml* as much as possible esp. the adapter setting. AR-JDBC is perfectly capable of using the same adapter setting as under MRI (e.g. for built-in adapters such as `adapter: mysql2`). To tune driver specific settings you might provide a JDBC URL string with parameters e.g. 
```yaml
production:
  adapter: mysql2
  username: blog
  password: blog
  url: "jdbc:mysql://localhost:3306/blog?profileSQL=true"
```
but it is not necessary since you might specify *database:* and use *properties:* instead :

```yaml
production:
  adapter: mysql
  username: blog
  password: blog
  database: blog
  properties: # specific to com.mysql.jdbc.Driver
    profileSQL: true
    connectTimeout: 60000
```

This way (using the specific *adapter:* name) you also do not need to remember the Java driver class name since it's resolved specific to the DB adapter, with a plain old `adapter: jdbc` setting you would need to specify a driver and if your driver is not JDBC 4.0 compliant an alive SQL as well e.g.

```yaml
staging:
  adapter: jdbc
  url: "jdbc:as400://dbhost/;database name=RAILS_DB1"
  driver: com.ibm.as400.access.AS400JDBCDriver
  connection_alive_sql: "SELECT 1 FROM sysibm.tables FETCH FIRST 1 ROWS ONLY"
  schema: DB2XB12
  username: ferko
  password: suska
```
this quite extensive configuration could have been avoided simply using :

```yaml
staging:
  adapter: as400
  database: RAILS_DB1
  schema: DB2XB12
  username: ferko
  password: suska
```
the *connection_alive_sql:* setting was only needed as long as you do not use a JDBC 4.0 driver, which in case of JTOpen (7.9) means downloading *jtopen_7_9_jdbc40_jdk6.zip* instead of the "plain"  *jtopen_7_9.zip* from http://sourceforge.net/projects/jt400/files/JTOpen-full/7.9/ .

**NOTE:** Always use a JDBC 4.0 compliant driver if possible since AR-JDBC 1.3.0 requires Java 6 at minimum and thus you do have it available within your Java install. Older drivers will still work but might need setting a *connection_alive_sql:* otherwise we won't be able to check whether a connection is valid (JDBC 4.0 provides a `isValid` API). This applies mostly to *adapter: jdbc* as for specific adapters we set a correct alive SQL whenever necessary.

<a name="system-properties">
## System (ENV) Properties