SqlBoxContext是一个无会话的(Sessionless)、线程安全的轻量级对象，最简单的使用方法是随时可以用new SqlBoxContext() 或 new SqlBoxContext(DataSource)方法创建一个实例，这样对于新手来说可以很快上手使用，但是对于需要它提供更多功能的情况下(如事务、日志等)，就必须进行更多配置，SqlBoxContext的构建参数里有一个SqlBoxContextConfig参数，就是专门用于这个配置功能的。通常的配置方式如下：
```
DataSource dataSource=....;
SqlBoxContextConfig config=new SqlBoxContextConfig();
config.setXXXX1();
config.setXXXX2();
....
SqlBoxContext ctx=new SqlBoxContext(dataSource, config);
```

SqlBoxContextConfig对象有以下方法:
setAllowSqlSql(Boolean);//开启或关闭日志输出功能，详见“日志配置”一节  
setLogger(DbProLogger);//设定一个日志处理器，详见“日志配置”一节  
setBatchSize(Integer);//设定批处理默认缓存条数，详见“批处理”一节  
setConnectionManager(ConnectionManager);//设定连接管理器，详见“事务配置”一节  
setInterceptors(List<ResultSetHandler>);//设定一组Handler类实例，详见“Handler类介绍”一节  
setTemplateEngine(SqlTemplateEngine);//设定SqlBoxContext的模板引擎，详见“模板配置”一节  
setDialect(Dialect dialect);//手工指定SqlBoxContext的数据库方言，而不是由jSqlBox自动根据DataSource来判断方言类型  


