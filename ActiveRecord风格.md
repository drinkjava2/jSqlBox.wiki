#### SQL写法: ActiveRecord风格

继承于ActiveRecord类或实现了ActiveRecordSupport接口的实体类，将拥有insert/update/delete等CRUD方法和一个box()方法可用来在运行期动态更改配置。jSqlBox项目命名的由来即因为这个box()方法。 
```
User user = new User(); //注:User类继承于ActiveRecord类
user.box().setContext(ctx); // 设定一个SqlBoxContent
user.setName("Sam");
user.setAddress("Canada");
user.insert();
user.setAddress("China");
user.update();
User user2 = user.load("Sam");
user2.delete();
```
对于继承于ActiveRecord的User类来说，要使用ActiveRecord的insert等方法，还必须通过user.box()方法来获取一个SqlBox类型的动态配置类实例，并调用它的setContext方法来设定一个SqlBoxContent，这有点麻烦，所以通常的做法是如下:  

在程序启动时调用静态方法SqlBoxContext.setDefaultContext(ctx)方法设定一个全局缺省上下文，当一个ActiveRecord实体没有设定任何SqlBoxnContext实例时，就默认使用这个全局缺省上下文，种做法的优点是在业务方法里完全看不到持久层工具的影子，也就是说持久层对业务层是零入侵的：
```Java
    user = new User("Sam", "Canada").insert();
    user.setAddress("China");
    user.update();
    user2 = user.load("Sam");
    user2.delete();
```
上述这种方式是ActiveRecord模式的特例，适用于单数据源的场合，当用到多个数据源在同一个项目中时，还是必须用xxx.box.setContext(ctx)方法来为每个ActiveRecord实体设定它的SqlBoxContext实例。
