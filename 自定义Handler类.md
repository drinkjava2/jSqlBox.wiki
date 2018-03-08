自定义Handler类在jSqlBox中是很简单的，例如自定义一个Handler类，在SQL执行前打印一段"Hello",结束后打印"Bye"，示例如下：
```
  public static class MyAroundSqlHandler implements ResultSetHandler, AroundSqlHandler {
  @Override
  public String handleSql(QueryRunner query, String sql, Object... params) {
   System.out.println("Hello");
   return sql;
  }

  @Override
  public Object handleResult(QueryRunner query, Object result) {
   System.out.println("Bye");
   return result;
  }

  @Override
  public Object handle(ResultSet result) throws SQLException {
   return result;
  }
 }
```
如果在jSqlBox环境下，参数QueryRunner 可以强制转换为SqlBoxContext类型。

主程序中就可以这样使用了:
```
List<Map<String, Object>> result = 
  ctx.nQuery(new Wrap(new MapListHandler(), new MyAroundSqlHandler()),
	 "select u.* from DemoUser u where u.age>?", 0);
```