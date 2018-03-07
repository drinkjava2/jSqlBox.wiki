#### SQL写法10: SqlMapper风格 
(个人理解的SqlMapper是指在方法体上绑定一个SQL,调用这个方法时就相当于运行这个SQL并返回相应的结果）  

在jSqlBox中，SqlMapper风格是与ActiveRecord合体的，只能在ActiveRecord的子类（或抽象子类）上实现SqlMapper配置，这种做法可以将继承来的简单的CRUD方法、SqlMapper方法和其它业务方法统一到同一个实体类上去，达到贫血模型和充血模型合二为一的效果。与MyBatis等工具只能将@SQL注解放在接口的抽象方法上不同，jSqlBox推荐将@Sql注解放在普通方法上。
```
@Handler(MapListHandler.class)
@Sql("select * from users where name=? and address=?")
public List<Map<String, Object>> selectUsers(String name, String address) {
    return guess(name, address);
};
//主程序中：
List<Map<String, Object>> users = new User().selectUsers("Tom", "China");
```
上面的guess方法是由ActiveRecord提供的，用来根据当前方法的参数、SQL配置、Handler类配置，自动运行SQL并装配成需要的结果返回。jSqlBox关于SqlMapper方面只有@Sql和@Handler两个注解，虽然功能比较弱，而且看起来guess方法也要多打几个字。但是优点是当遇到复杂的映射时，程序员随时可以将guess方法踢开，手工进行SQL的执行和返回结果的装配，相比与MyBatis复杂的XML配置或注解配置来说，更简单明了。

SqlMapper风格之二: 使用Java多行文本
```
public List<User> selectUsersByText2(String name, String address) {
   return ctx().nQuery(new EntityListHandler(User.class), guessSQL(), name, address);
}
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
//主程序中：
List<User> users2 = new User().selectUsersByText2("Tom", "China");
```
利用Java的/*-注释来实现多行文本支持，这是一个黑科技，付出的代阶是需要将Java实体类源码放在Resource目录而不是src目录，并在Maven中配置。详见"多行SQL文本"菜单链接中的介绍。guessSQL()方法自动判断出这个方法的SQL文本，是Sql注解或多行文本之一。这种方式实现多行文本支持的优点是可以利用IDE快速定位到SQL文本。

SqlMapper风格之三: 抽象类实例化
```
public abstract List<User> selectUsersByText(String name, String address);
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
//主程序中：
AbstractUser user = ActiveRecord.create(AbstractUser.class);
List<User> users2 = user.selectUsersByText("Tom", "China");
```
这纯粹是个试验大于实用的黑科技了，如果说多行文本还比较麻烦的话，这个甚至不能保证能运行了。不光需要将Java抽象类的源码放在Resource目录下，而且还用到了动态编译技术，不保证所有Java环境下都能编译通过(仅在Tomcat/WebLogic上测试过)。生成的user实例是AbstractUser的一个子类，而不是一个代理类。 

SqlMapper风格之四: 接口类实例化, 定义一个接口，返回一个代理类(正在考虑中)
```
public List<User> selectUsersByText(String name, String address);
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
//主程序中：
User user = ActiveRecord.create(AbstractUser.class);
List<User> users2 = user.selectUsersByText("Tom", "China");
```
这个功能在jSqlBox中未实现，从技术角度来说没有问题，Spring和MyBatis早已实现，但对于我来说，一是因为太忙了，二是本人不是太喜欢，这种写法的唯一优点就是省略了方法体 "return guess(参数);",  少打了几个字，带来的问题却不少，打破了"ActiveRecord"与"SqlMapper"合体的理念，当遇到复杂的映射时，注解配置或XML配置都有隔靴搔痒之嫌，最简单的办法就是赤膊上阵，在方法体里自已装配对象，但问题是接口是不支持方法体的。
