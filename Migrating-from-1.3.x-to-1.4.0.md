## WiP (1.4 not released yet)

If you happen to be upgrading from 1.2, please read [[Migrating from 1.2.x to 1.3.0]] first!

All of our supported DB adapters shall have standalone adapter and column classes in 1.4. While `ArJdbc` spec modules are still there to stay, there are new conventions for resolving pieces such as `ArJdbc::MySQL::Column` for the (JDBC) column class to be used and `ArJdbc::HSQLDB::JdbcConnection` to return the (internal) connection's type that will be instantiated when creating an AR adapter.

AR-JDBC's `ActiveRecord::JDBCError` is now itself of a `ActiveRecord::StatementInvalid` kind, and it won'be wrapped when there are SQL statement `execute` failures (in another `StatementInvalid` error as it used to be). More over the class has been extended as it will usually wrap a (native) `SQLException` as the `cause`, thus one can easily consult the DB specific `error_code` or whether the exception is `recoverable?` etc.

On Derby/HSSQLDB/H2/MSSQL/Oracle an `ArgumentError` is raised from `remove_index` if the index is non existent, previously these were not aligned with AR conventions and raised a `ActiveReciord::JDBCError`.

### Configuration

* **retry_count: 1** is no longer configured (no retries will be made by default) and shall be considered deprecated, we will keep the (built-in) support for retrying JDBC connection in case of failures ... 

* **adapter_spec: / adapter_class:** might no longer be filled out in the `config`, these were internals anyways

* ___

### JNDI (2.0)