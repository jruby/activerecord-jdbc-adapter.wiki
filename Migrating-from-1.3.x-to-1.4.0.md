**NOTE:** If you happen to be coming from an "old" 1.2 release, please read [[Migrating from 1.2.x to 1.3.0]] first!

All of our supported DB adapters shall have standalone adapter and column classes. ArJdbc modules are still there to stay and there are even new conventions over resolving pieces such as `ArJdbc::MySQL::Column` returns the (JDBC) column class and `ArJdbc::HSQLDB::JdbcConnection` the underlying (internal) connection's type.

### Configuration

* **retry_count: 1** is no longer configured (no retries will be made by default) and shall be considered deprecated, we will keep the (built-in) support for retrying JDBC connection in case of failures ... 

* **adapter_spec: / adapter_class:** might no longer be filled in case an adapter class is being used