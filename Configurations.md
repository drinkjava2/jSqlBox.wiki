SqlBoxContext is a sessionless lightweight object. The easiest way to use it is to create an instance with the new SqlBoxContext() or new SqlBoxContext(DataSource) method, so that it can be used quickly for newcomers, but for the need In the case of changing the default configuration and providing more functions (such as transaction management, log output, etc.), more configuration is necessary. There are two ways to configure SqlBoxContext (previously 3 types, the SqlBoxContextConfig class has been removed since version 2.0.4):

### 1. Set each SqlBoxContext directly with the set method.
Examples of use are as follows:
```
SqlBoxContext ctx=new SqlBoxContext(ds);
ctx.setDialect(Dialect.H2);//Set dialect
ctx.setAllowShowSQL(true); //Allow log output
```
SqlBoxContext is a pseudo-thread-safe object. All methods that start with set are not thread-safe, but as long as these set methods are called only once when the program starts, it will not affect the thread safety of the SqlBoxContext instance.
All configuration methods are as follows:
```
setAllowShowSQL(Boolean) //Enable or disable the log output function, see below
setBatchSize(Integer) / / set the default number of batch cache, see below
setConnectionManager (ConnectionManager) / / set the connection manager, see "transaction configuration"
setLogger(DbProLogger) //Set a log handler, see below
setMasters(DbPro[]) //Set a set of main libraries, see "Division Tables"
setMasterSlaveOption(SqlOption) / / set the master-slave library access strategy, see "sub-library table"
setName (String) / / set a name for yourself, see "sub-library table"
setSlaves(DbPro[]) //Set a set of slave libraries, see "Partition table"
setSqlHandlers(SqlHandler[]) //Set a set of global interceptors, see "Introduction to Handler class"
setSqlTemplateEngine(SqlTemplateEngine) //Set the template engine, see "tXxxx template method"
setDialect(Dialect) //Manually specify the database dialect of SqlBoxContext instead of guessing the dialect type automatically by jSqlBox based on DataSource
setShardingTools(ShardingTool[]) //Set a Sharding tool, see "Division Table"
setSnowflakeCreator (SnowflakeCreator) / / set a distributed primary key generator, see "sub-library table"
```

### 2. Call the setGlobalNextXxxx series static method:
Calling the static methods in the following SqlBoxContext can also achieve quick configuration purposes:
```
setGlobalNextAllowShowSql(Boolean)
setGlobalNextBatchSize(Integer)
setGlobalNextConnectionManager(ConnectionManager)
setGlobalNextIocTool(IocTool)
setGlobalNextLogger(DbProLogger)
setGlobalNextMasterSlaveOption(SqlOption)
setGlobalNextSqlHandlers(SqlHandler...)
setGlobalNextTemplateEngine(SqlTemplateEngine)
setGlobalNextDialect(Dialect)
setGlobalNextShardingTools(ShardingTool[])
setGlobalNextSnowflakeCreator(SnowflakeCreator)
setGlobalNextSqlMapperGuesser(SqlMapperGuesser)
```
These methods tell SqlBoxContext what the default global configuration parameters are. All methods start with "setGlobalNext", indicating that it is a global switch method, which will affect the default configuration of the next SqlBoxContext of the entire project, so be careful when using it, usually only run once at the beginning of the program, set each The default parameters. Note that it only affects the creation of the next SqlBoxContext instance. For example, calling SqlBoxContext.setGlobalNextAllowShowSql(true) if the SqlBoxContext has been created does not affect the previously created SqlBoxContext instance.

There is no such thing as reading configuration files in jSqlBox. All configurations are done through Java code. For those situations where you need to change the configuration by reading the configuration file, please implement the conversion of the configuration file to the Java configuration. This is the program. The basic skills of the staff.

### There is also a special static configuration in the SqlBoxContext
SqlBoxContext.setGlobalSqlBoxContext(SqlBoxContext);
Indicates the default global SqlBoxContext instance that sets the entire project, usually used for ActiveRecord instances in a single data source, for example:
New User().insert();
This usage, if the User instance does not configure its own SqlBoxContext (see the "ActiveRecord" section), it will call this default global SqlBoxContext instance for database access operations.
The default global SqlBoxContext instance can be obtained in the program using the static method SqlBoxContext.getGlobalSqlBoxContext() or JSQLBOX.gctx() method.

### SqlBoxContext each setting method detailed

#### setAllowShowSQL(Boolean) Turn log output on or off
This setting is used to set whether to allow jSqlBox to output logs. The default is off.
Usually open this switch to see the log output, but not necessarily, it is also related to the log tool configured by jSqlBox, and the configuration file of the log tool itself.

#### setBatchSize(Integer) Set the default number of batch caches
jSqlBox has a batch switch function, SQL batch insert, update statements are cached in memory, and then call the database batch function (if supported) to refresh to the database at a time to speed up, setBatchSize method is used to set the cache size The default is 300. (See the “Batch Processing” section for details)

#### setConnectionManager(ConnectionManager) Setting up the connection manager
This is related to the transaction, please see the section "Transaction Configuration" for details.

#### setLogger(DbProLogger) //Set a log handler
Set a log processor, the log processor must implement the DbProLogger interface. There are 4 methods info, warn, error, and debug that need to be implemented.
If you do not set the log processor, you will use the system's own DefaultDbProLogger instance, which is based on such a strategy:
If the system finds that commons-logging exists in the project classpath, use it if Commons-
Logging is configured to call Log4J, and then it uses Log4j as the log output (if Log4j is configured as SLF4J...). If commons-logging is not found, jSqlBox will use the java.util.logging.Logger that comes with the JDK. This design is to ensure that jSqlBox can find a Logger in any environment.
If you are not satisfied with the jSqlBox's own log processor, you can use the setLogger method to replace it.

#### setSqlHandlers(SqlHandler[]) Set a set of global interceptors
Used to set one or more interceptors for the current SqlBoxContext. All the pintea-based SQL operations based on this SqlBoxContext instance are handled by the interceptor. See "Handler Class Introduction" for details.

#### setSqlTemplateEngine(SqlTemplateEngine) Setting the template engine
jSqlBox comes with a simple template engine, but it can use the setSqlTemplateEngine method to switch the template engine configuration, which has been introduced in the "t series template method" section. Note that the template engine can be set not only in the SqlBoxContext, but also as a method parameter in the pintea system for temporary use.

There is an example in the jSqlBox demo/jsqlbox-beetlsql directory that demonstrates how to customize your own SQL template in jSqlBox. This example uses BeetlSql as the template engine. Because the BeetlSql development team may not have thought of someone to extract its template engine, so the template function and the persistence layer function are too tightly combined, it is not easy to strip, open some unconventional methods, and some minor problems, such as providing a data source. Initialize BeetlSQL, which is not necessary for a template function. However, as an example project, the problem is not big.

#### setDialect(Dialect) Specify database dialect
Specify the database dialect of the SqlBoxContext instance instead of guessing the dialect type based on the DataSource. If you do not specify a dialect when constructing a SqlBoxContext instance, it will get a connection from the DataSource, read the MetaData of the database, and automatically guess the current database dialect type. (See the jDialects project for details).
 
#### setName(String) Set a name for yourself
Set the name of the current SqlBoxContext instance. In some cases (such as in the sub-database sub-table environment), you can use this name to distinguish different context instances.

#### The following is the configuration related to the sub-library table. For details, please refer to the section “Sub-database sub-table”.
setMasterSlaveOption(SqlOption) Sets the master-slave library access policy
setMasters(DbPro[]) sets a set of main libraries
setSlaves(DbPro[]) sets a set of slave libraries
setShardingTools(ShardingTool[]) Set a Sharding tool
setSnowflakeCreator(SnowflakeCreator) sets up a distributed primary key generator instance