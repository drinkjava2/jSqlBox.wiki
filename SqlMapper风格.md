#### SQL写法: SqlMapper风格 

与MyBatis等工具将@SQL注解放在接口的抽象方法上不同，在jSqlBox中，SqlMapper是与ActiveRecord合体的，只能在ActiveRecord的子类（或抽象子类）上实现SqlMapper配置，这种做法可以将继承来的简单的CRUD方法、SqlMapper方法和其它业务方法统一到同一个实体类上去。
```
public class User extends ActiveRecord{
  //getters &setters

  @Handler(MapListHandler.class)
  @Sql("select * from users where name=? and address=?")
  public List<Map<String, Object>> selectUsers(String name, String address) {
      return guess(name, address);
  };
}
//主程序中：
List<Map<String, Object>> users = new User().selectUsers("Tom", "China");
```
上面的guess方法是由ActiveRecord提供的，用来根据当前方法的参数、SQL配置、Handler类配置，自动运行SQL并装配成需要的结果返回。 
　　  
　　  
SqlMapper风格之二: 使用Java多行文本
```
public class User extends ActiveRecord{
 //getters &setters

 public List<User> selectUsersByText2(String name, String address) {
    return guess(name, address);
 }
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
}
//主程序中：
List<User> users2 = new User().selectUsersByText2("Tom", "China");
```
上例中如果不用guess方法，也可以手工执行SQL并返回结果，如用下行来代替效果是一样的：  
return ctx().nQuery(new EntityListHandler(User.class), guessSQL(), name, address);  
上例中的ctx()方法是ActiverRecord类提供的，返回当前的SqlBoxContext实例。  
guessSQL()方法也是ActiverRecord类提供的，用来获取当前方法的SQL文本，可以是@Sql注解中的或多行文本中的，如果两个都有，以@Sql的为准。

利用Java的/*- */注释来实现多行文本支持，是个黑科技，详细介始请见[这里](https://my.oschina.net/drinkjava2/blog/1611028)，优点是可以利用IDE快速定位到SQL文本。 缺点是需要将Java实体类源码放在Resources目录而不是src目录，并在Maven的<build><plugins>节点中添加如下配置:
```
     <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>build-helper-maven-plugin</artifactId>
        <version>1.12</version>
        <executions> 
          <execution>
            <id>add-source</id>
            <phase>generate-sources</phase>
            <goals>
              <goal>add-source</goal>
            </goals>
            <configuration>
              <sources>
                <source>src/main/resources</source>
              </sources>
            </configuration>
          </execution>  
          <execution>
              <id>add-test-source</id>
              <phase>generate-sources</phase>
              <goals>
                <goal>add-test-source</goal>
              </goals>
              <configuration>
                <sources>
                    <source>src/test/resources</source>
              </sources>
              </configuration>
            </execution> 
        </executions>
      </plugin> 
```
以上只是针对Maven+Eclipse开发环境，如果使用Gradle或其它开发环境的，请自行想办法配置。  
　　  
　　  
SqlMapper风格之三: 抽象类实例化
```
public abstract class AbstractUser extends User{//这里User是ActiverRecord子类 

  public abstract List<User> selectUsersByText(String name, String address);
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
}
//主程序中：
AbstractUser user = ActiveRecord.create(AbstractUser.class);
List<User> users = user.selectUsersByText("Tom", "China");
```
这纯粹是个试验大于实用的黑科技了，如果说多行文本支持配置还比较麻烦的话，这个甚至不能保证能运行了。不光需要将Java抽象类的源码放在Resource目录下，而且还用到了动态编译技术，不一定在所有的Java环境下都能编译通过(仅在Tomcat/WebLogic上测试过)。生成的user实例是AbstractUser的一个子类，而不是一个代理类。 
　　  
　　  
SqlMapper风格之四: 接口类实例化(正在考虑中)
```
public interface UserDao{ 
public List<User> selectUsersByText(String name, String address);
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
//主程序中：
UserDao userDao= ActiveRecord.create(UserDao.class);
List<User> users= userDao.selectUsersByText("Tom", "China");
```
这个功能在jSqlBox中未实现，从技术角度来说没有问题，Spring和MyBatis早已实现，而且不需要用到黑科技，只需要用Java的动态代理即可。但对于我来说，不是太喜欢，视将来是否有用户需要再考虑实现它。这种写法的唯一优点就是省略了方法体 "return guess(参数);",  少打了几个字，带来的问题却不少，它打破了"ActiveRecord"与"SqlMapper"合体的理念，当遇到复杂的映射时，注解配置或XML配置都有隔靴搔痒之嫌，最简单的办法就是赤膊上阵，在方法体里自已动手装配对象，代码能解决的问题，没必要用配置来解决，但问题是接口是不支持方法体的，与其如此，还不如从一开始，就配置在实体类的方法上。