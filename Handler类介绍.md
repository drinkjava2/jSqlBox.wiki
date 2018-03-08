Handler类在有些持久层工具被称为Interceptor，因为它可以在SQL的执行前后对SQL文本或返回结果进行加工，从而实现一些特殊目的，如日志输出、结果集装配等， 在jSqlBox中，Handler类是可以直接作为一个参数放在方法里参与查询的，这是从DbUtils的QueryRunner开始就有的一种查询方式，算是DbUtils的一个小亮点吧，如：
```
List<Map<String, Object>> result = 
  ctx.query("select u.* from DemoUser u where u.age>?", new MapListHandler(),0);
```
jSqlBox中的Handler类功能早已不止是简单地对结果集变换，但是因为DbUtils设计架构的问题，jSqlBox的所有Handler类也只能继承于ResultSetHandler了，这可以算是jSqlBox架构上的一个小遗憾吧。
　　  
从Handler类的来源来看，主要分为三类：  
DbUtils的Handler类比较简单，只能对SQL查询的返回结果进行变换，主要有以下几个：  
ArrayHandler  
ArrayListHandler  
BeanHandler  
BeanListHandler  
BeanMapHandler  
ColumnListHandler  
KeyedHandler  
MapHandler  
MapListHandler  
ScalarHandler  
具体每个Handler的作用请参见DbUtils的使用手册，这里不多作介绍。  
　　  
jSqlBox的jDbPro模块在继承DbUtils的基础上，又添加了如下Handler接口/类：  
BeforeSqlHandler： 这是一个接口，实现了这个接口的类可以在SQL执行前对SQL文本进行变换。  
AroundSqlHandler： 这是一个接口，实现了这个接口的类可以在SQL执行前对SQL文本进行变换，执行后对结果集进行变换。  
CacheSqlHandler： 这是一个接口，实现了这个接口的类可以在SQL执行前判断SQL是否已在缓存中，如果在缓存中且未过期将直接返回缓存值。  
SimpleCacheHandler：这是系统自带的实现了CacheSqlHandler接口的一个缓存Handler, 利用内存HashMap实现了简单的LRU查询缓存。  
PrintSqlHandler：这是一个类，用于打印SQL,通常用于开发阶段调试用。  
Wrap：这是一个类，作用是将不同的Handler打包在一起，这样一个方法里就可以塞进多个Handler了, 使用示例如下:  
```
List<DemoUser> result = ctx.nQuery(new Wrap(new EntityListHandler(DemoUser.class),
  new PaginHandler(1, 5), new PrintSqlHandler()), "select u.** from DemoUser u where u.age>?", 0);
```
　　  
jSqlBox在继承jDbPro的基础上，又添加了如下Handler接口/类：  
PaginHandler：这是一个类，使用示例见上，用于将普通SQL转化为分页SQL，其内部调用了jDialects的分页函数。  
EntitySqlMapListHandler：这是一个类，用于处理"select u.** from ..." 这种非标SQL，将其转化为数据库能识别的普通SQL。  
EntityListHandler： 这是一个类，用于处理"select u.** from ..." 这种非标SQL, 并将查询结果装配在一个实体List。  
EntityNetHandler：这是一个类，用于处理"select u.** from ..." 这种非标SQL, 并将查询结果装配成一个EntityNet。
 
Handler类还有两种特殊的用法:  
用法1：全局Handler
在SqlBoxContext构造时，可以设定一组Handler类，这组Handler类将会在所有SQL执行时被调用，所以被称为全局Handler:
```
DataSource ds=....;
SqlBoxContextConfig config=new SqlBoxContextConfig();
config.getResultSetHandlers(new PrintSqlHandler(), new SimpleCacheHandler());
SqlBoxContext ctx=new SqlBoxContext(ds, config);
```

用法2：线程局部变量Handler
利用线程局部变量，可以随时给任何jSqlBox的查询、执行方法设定一组Handler类，不需要作为方法体的参数传入:
```
ctx.getThreadedSqlInterceptors().add(new PaginHandler(1, 5));
ctx.getThreadedSqlInterceptors().add(new PrintSqlHandler());
try{
 ctx.nQuery("select * from users");
} finally{
 ctx.getThreadedSqlInterceptors().clear();
}
```
注意：这种用法必须用try...finally确保清除线程局部变量，以避免线程局部变量泄漏造成后面的程序出错。




