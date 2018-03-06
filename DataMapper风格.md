#### SQL写法： DataMapper风格

DataMapper风格，实际上就是通常类似Hibernate的session.save(pojo)这种写法。jSqlBoxContext有insert/update/delete/load等方法，可以根据POJO类的配置(见jDialects项目)转化为一条插入/更新/删除SQL并执行。从易用性方面考虑，jSqlBox强烈建议实体类继承于ActiveRecord类，但是对于纯粹的POJO类，jSqlBox也是支持的，因为有时候POJO类因为某些原因，不能继承于ActiveRecord类。
```Java
    User user = new User("Sam", "Canada");
    ctx.insert(user);
    user.setAddress("China");
    ctx.update(user);
    User user2 = ctx.load(User.class, "Sam");
    ctx.delete(user2);
```
jSqlBoxContext是无会话(Sessionless)的轻量级工具，实体Bean总是无状态的(实际上内存里有一个配置缓存)，不分什么VO、PO、DTO之类的，从View层传来的Form Bean可以直接用insert方法存到数据库，从数据库load出来的实体bean可以直接传递到view层。