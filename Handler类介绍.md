jSqlBox Handler类

在jSqlBox中，Handler类是可以直接作为一个参数参与SQL查询的，这是从DbUtils的QueryRunner开始就有的一种查询方式，如：
```
List<Map<String, Object>> result = ctx.query("select u.* from DemoUser u where u.age>?", 
      new MapListHandler(),0);
```