jSqlBox all related to paging, DDL generation, entity source generation, primary key, function transformation, entity annotation analysis and other cross-database related functions, rely on the jDialects module.
jDialects is a stand-alone project that supports more than 80 database dialects for third-party DAO tools. For a detailed introduction to it, please go to its home page to learn: [jDialects Home] (../../jdialects)

The TableModel class in jDialects occupies an important position in jSqlBox. TableModel is a virtual data table model that is independent of the actual database. jSqlBox also relies on this virtual table model to support dynamic configuration of entities. Please refer to “Fixed and Dynamic” for details. "Configuration" chapter.

After creating a SqlBoxContext instance using the SqlBoxContext ctx= new SqlBoxContext(dataSource) method, you can use the ctx.getDialect() method to get the Dialect instance of the current data source. Of course, you can also manually specify the dialect type of SqlBoxContext, which can avoid reading the meta information of the database and more accurately specify the dialect type. See the chapter "Configuration of jSqlBox" for details.

jDialects has a lot of features, please see its homepage for details. Here is a brief introduction:
1. Cross-database DDL script generation function   
```
String[] ddls = ctx.toCreateDDL(HelloWorldTest.class);
ctx.toCreateDDL() is equivalent to the ctx.getDialect().toCreateDDL
``` 
Above method converts an entity class into a DDL script corresponding to the current database. There are similar toDropDDL methods (generate delete scripts) and toDropAndCreateDDL methods (generate delete and create scripts).

2. Generate Java entity class source code from the database   
The following method will read all the tables in the database and generate the entity class source code:
```
TableModelUtils.db2JavaSrcFiles(DataSource ds, Dialect dialect, boolean linkStyle,
            Boolean activeRecord,String packageName, String outputfolder);
```
The first parameter is the JDBC data source, the second parameter is the dialect type, the third parameter indicates whether the chain setter is generated, and the fourth parameter indicates whether the entity class inherits from the jSqlBox ActiveRecord class (otherwise, a pure POJO), the fifth parameter is the java package name, and the sixth parameter is the output directory, for example "C:/java_entity/output".

3. Pagination function   
In the place where the SQL text appears, you can use the dialect.pagin(pageNumber, pageSize, sql) method to convert a normal SQL into a paging SQL corresponding to the current database dialect. In jSqlBox, the ctx.pagin() method is equivalent to ctx. getDialect().pagin() method.
Pagination example:  
```
List<Map<String, Object>> users = ctx.iQuery(new MapListHandler(), ctx.pagin(2, 5, "select concat(firstName, ' ', lastName) as UserName, age from users where age>?" ), 50);
```

jSqlBox can also use paging interceptor for paging, for example:
```
List<User> users = ctx.iQuery(new EntityListHandler(User.class), new PaginHandler(2, 5), "select * from users where age>?", param(0));
```

Using the static introduction of the JSQLBOX method, the above example can also be abbreviated as follows:   
```
List<User> users = eFindAll(User.class, " where age>?", param(0), pagin(2, 5));   
```
Parameters such as interceptors can appear anywhere in most SQL methods and CRUD methods. This is a feature of the jSqlBox project (see the iXxxx series of methods). Unlike other DAO tools, jSqlBox does not have a specially defined paging query method. Instead, the paging interceptor can be passed in almost all SQL methods and CRUD methods.

When you are not sure if the paging interceptor exists, you can also pass the no-page breaker noPagin(), as shown in the following example:   
```
Public void pageQuery(Object... conditions) {
 iQueryForLongValue("select count(1) from sys_user where 1=1 ", conditions, noPagin());
 iQueryForEntityList(DemoUser.class, "select * from sys_user where 1=1 ", conditions, " order by id");
}
```

Another uncommon way is to use the ThreadLocal technique (see the interceptor section of jSqlBox for details). The above example can also be written as:
```
SqlBoxContext.setThreadLocalSqlHandlers(pagin(2, 5));
List<User> users = eFindAll(User.class, " where age>?", param(0));
```

5. Function transformation function
The functions supported by different databases vary widely. With jDialects, in the place where SQL text appears, you can use the dialect.trans(sql) method to convert a SQL containing "general function" into the native SQL corresponding to the current database dialect, in jSqlBox. The ctx.trans() method is equivalent to the ctx.getDialect().trans() method.

6. Pagination and function transformation combined  
The ctx.paginAndTrans(pageNumber, pageSize, sql) method can perform paging and function transformation on sql at the same time.

7. Primary key generation and JPA annotation support  
jDialects supports ten primary key generation methods and annotations, a distributed primary key generator (snowflake algorithm), and is compatible with the main JPA annotations. Please refer to its home page and the jSqlBox sub-table table.  

jDialects was developed for use as a standalone tool. It has a separate distribution on Maven and it does not have any third-party dependencies. Conversely, jSqlBox relies on jDialects for this module.