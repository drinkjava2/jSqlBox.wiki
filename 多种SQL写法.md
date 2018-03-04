jSqlBox继承于DbUtils内核、无会话的架构设计，使得它支持SQL的写法多种多样，从最底层的控制连接的开启关闭到最顶层的ActiveRecord和NoSql式对象关联查询都有，从SQL写法这个角度来看，可以说是一个“全栈” 的持久层工具了。

以下为各种SQL写法的快速一览，具体每种SQL的详细介绍请点击右侧的菜单。

SQL写法1 - 带Connection参数，手工负责连接的获取和关闭, 这是SqlBoxContext继承于DbUtils的QueryRunner的方法。
```Java
     Connection conn = null;
    try {
      conn = ctx.prepareConnection();
      ctx.execute(conn, "insert into users (name,address) values(?,?)", "Sam", "Canada");
    } catch (SQLException e) {
      e.printStackTrace();
    } finally {
      try {
        ctx.close(conn);
      } catch (SQLException e) {
        e.printStackTrace();
      }
    }
```
     
     
     
SQL写法2 - 无Connection参数, 也是继承于DbUtils的QueryRunner。无需关心连接的获取和关闭，使用这种方式要注意SqlBoxContext的生成必须提供一个dataSource构造参数。
```Java
    try {
      ctx.execute("insert into users (name,address) values(?,?)", "Sam", "Canada");
    } catch (SQLException e) {
      e.printStackTrace();
    }
```
     
     
     
SQL写法3 - nXxxx()方法，从jDbPro模块开始新加入的方法，不用再捕捉SqlException异常。SqlException异常转化为RuntimeException异常抛出，这种方式通常与支持声明式事务的AOP工具如Spring联用(详见demo中的jBooox或jsqlbox-spring两个项目中的示例)。
```Java
    ctx.nExecute("insert into users (name,address) values(?,?)", "Sam", "Canada");
```
  
  
SQL写法4 - iXxxx()方法，SQL内嵌参数风格，在SQL里直接写参数，参数暂存在Threadlocal中,SQL执行时自动转化为preparedStatement，这种方式的优点是被赋值的字段和实际参数可以写在同一行上,字段多时利于维护，也方便根据不确定的条件动态拼接SQL，这是始于jSqlBox的技术创新。
```Java
  ctx.iExecute("insert into users (", //
    " name ,", param0("Sam"), //
    " address ", param("Canada"), //
    ") ", valuesQuesions());
```
  
  
SQL写法5 - tXxxx()方法, 模板风格，利用模板来存放SQL变量:
```Java
    Map<String, Object> params=new HashMap<String, Object>();
    User sam = new User("Sam", "Canada") 
    params.put("user", sam);
    ctx.tExecute(params,"insert into users (name, address) values(#{user.name},#{user.address})");
```
  
  
SQL写法6 - xXxxx()方法，模板风格和Inline风格的结合使用：
```Java
    put0("user", new User("Sam", "Canada"));
    ctx.xExecute("insert into users (name, address) values(#{user.name},#{user.address})");
```
  
  
SQL写法7 - Data Mapper数据映射风格，与Hibernate中的写法一样。从性能方面考虑，jSqlBox建议实体类继承于ActiveRecord类，但是对于纯粹的POJO类，jSqlBox也是支持的。与Hibernate不同的是, jSqlBox不对实体作代理化处理。 
```Java
    User user = new User("Sam", "Canada");
    ctx.insert(user);
```
  
  
SQL写法8 - ActiveRecord风格，继承于ActiveRecord类的实体类，自动拥有insert/update/delete等CRUD方法和一个box()方法可用来在运行期动态更改配置。
```
    user = new User();
    user.setName("Sam");
    user.box().setContext(ctx); // set a SqlBoxContext to entity
    user.insert();
```
  
  
以下是ActiveRecord风格的一个变种，使用这种写法的前提是必须在程序启动时调用SqlBoxContext.setDefaultContext(ctx)方法设定一个全局缺省上下文，适用于单数据源场合。这种写法的优点是业务方法里完全看不到持久层工具的影子: 
```Java
    User user = new User("Sam", "Canada").insert();
```
  
  
SQL写法9 - 链式风格，严格来说这种风格还是应该归类于ActiveRecord模式：
```Java
   链式风格之一：
   new User().put("id","u1").put("userName","user1").insert(); 
   
   链式风格之二：
   new Address().put("id","a1","addressName","address1","userId","u1").insert();
   
   链式风格之三：
   new Email().putFields("id","emailName","userId");
   new Email().putValues("e1","email1","u1").insert();
   new Email().putValues("e2","email2","u1").insert();   
``` 
  
  
SQL写法10 - SqlMapper风格(我理解的SqlMapper是指在Java方法上配置好一个SQL文本,以后调用这个方法将自动转为对SQL的调用，如有不对处还望指正), 对于jSqlBox来说，SqlMapper风格是可以与ActiveRecord合体的，这样就可以将继承来的简单的CRUD操作与复杂的SQL操作统一到同一个实体类上去了，这可能接近理想中的充血模型了。

SqlMapper风格之一: 使用SQL注解
'''
@Handler(MapListHandler.class)
@Sql("select * from users where name=? and address=?")
public List<Map<String, Object>> selectUsers(String name, String address) {
    return this.guess(name, address);
};
//主程序中：
List<Map<String, Object>> users = user.selectUsers("Tom", "China");
'''
  
SqlMapper风格之二: 使用Java长文本
'''
public List<User> selectUsersByText2(String name, String address) {
   return this.ctx().nQuery(new EntityListHandler(User.class), this.guessSQL(), name, address);
}
	/*-
	   select u.** 
	   from 
	   users u
	      where 
	         u.name=? and address=?
	 */
//主程序中：
List<User> users2 = user.selectUsersByText2("Tom", "China");
'''






#### NoSQL查询
下面要介绍的是jSqlBox项目中的NoSql式查询方法，对于下图的一组关系数据库表格，User与Role是多对多关系，Role与Privilege是多对多关系，UserRole和RolePrivilege是两个中间表，用来连接多对多关系。如果用普通的SQL进行多表关联查询比较麻烦，jSqlBox中包含了一个TinyNet子项目，专门用于将关系数据库转化为内存中的图结构，从而可以运用NoSql式查询方法，在节点间浏览查询。
![image](orm.png)

NoSql查询示例1 一 查找u1和u2两个用户所具有的权限
```Java
    TinyNet net = ctx.netLoad(new User(), new Role(), Privilege.class, UserRole.class, RolePrivilege.class);
    Set<Privilege> privileges = net.findEntitySet(Privilege.class,
        new Path("S-", User.class).where("id=? or id=?","u1","u2").nextPath("C-", UserRole.class, "userId")
            .nextPath("P-", Role.class, "rid").nextPath("C-", RolePrivilege.class, "rid")
            .nextPath("P+", Privilege.class, "pid"));
    for (Privilege privilege : privileges)
      System.out.print(privilege.getId()+" ");
      
    输出结果：p1 p2 p3 
```
说明:
* netLoad方法将根据所给参数，调入所在表的所有内容，在内存中拼成TinyNet实例代表的图状结构。注意TinyNet不是线程安全类，在多线程环境下使用要小心。
* 与netLoad方法类似的一个方法是netLoadSketch方法，不是将全表加载，而是只加载所有主键和外键字段，这种懒加载可以提高性能并节约内存。
* Path用于定义一个查找路径，构造器的第一个参数由两个字母组成，首字母S表示查找当前节点，P表示查找父节点，C表示查找子节点。第二个字母"-"表示查找的中间结果不放入查询结果，"+"则放入查询结果，"*"表示递归当前路径查找所有节点并放入查询结果。第二个参数定义目标对象类、类实例或数据库表名，第三个参数为可变参数，为两个目标之间的关联属性或关联列(即单外键或复合外键的列名)，例如User和UserRole之间的关联字段为"userId"。
* Path的where()方法定义一个表达式，用于判断节点是否可以选中，表达式支持的关键字有: 当前实体的所有字段名、>、 <、 =、 >、=、 <=、 +、 -、 *、/、null、()、not 以及 equals、contains等常见字符串函数，详见手册或单元测试源码。
* Path的nextPath()方法用于定义下一个查找路径。

NoSql查询示例2 一 自动越级查询。示例1的写法比较啰嗦，下面是等价写法，用autoPath方法可以自动计算出搜索路径，从而实现越级查询：
```Java
    TinyNet net = ctx.netLoad(new User(), new Role(), Privilege.class, UserRole.class, RolePrivilege.class);
    Set<Privilege> privileges = net.findEntitySet(Privilege.class,
        new Path(User.class).where("id='u1' or id='u2'").autoPath(Privilege.class));
    for (Privilege privilege : privileges)
      System.out.print(privilege.getId()+" ");
```
注意autoPath方法仅适用于查找路径唯一的情况，如果从User到Privilege有多个不同路径通达，就不能应用autoPath方法，而必须写出全路径。

NoSql查询示例3 一 Java原生方法判断。用Java原生方法进行节点的判断，可以利用熟悉的Java语言而且支持实体字段的重构。以下示例查询Email "e1"和"e5"所关联的权限:
```Java
  @Test
  public void testAutoPath2() {
    insertDemoData();
    TinyNet net = ctx.netLoad(new Email(), new User(), new Role(), Privilege.class, UserRole.class,
        RolePrivilege.class);
    Set<Privilege> privileges = net.findEntitySet(Privilege.class,
        new Path(Email.class).setValidator(new EmailValidator()).autoPath(Privilege.class));
    for (Privilege privilege : privileges)
      System.out.println(privilege.getId());
    Assert.assertEquals(1, privileges.size());
  }

  public static class EmailValidator extends DefaultNodeValidator {
    @Override
    public boolean validateBean(Object entity) {
      Email e = (Email) entity;
      return ("e1".equals(e.getId()) || "e5".equals(e.getId())) ? true : false;
    }
  }
```

NoSql示例4  手工加载。 TinyNet的加载也可以手工按需加载，而不是用netLoad方法全表调入，例如下表运行两个SQL，分两次查询数据库并将结果合并成一个TinyNet实例：
```Java
    List<Map<String, Object>> mapList1 = ctx.nQuery(new MapListHandler(netProcessor(User.class, Address.class)),
        "select u.**, a.** from usertb u, addresstb a where a.userId=u.id");
    TinyNet net = ctx.netCreate(mapList1);
    Assert.assertEquals(10, net.size());

    List<Map<String, Object>> mapList2 = ctx.nQuery(new MapListHandler(),
        netConfig(Email.class) + "select e.** from emailtb as e");
    ctx.netJoinList(net, mapList2);
    Assert.assertEquals(15, net.size());
```
上例中两个星号这种写法是jSqlBox项目中唯一打破标准SQL写法的地方，它表示查询User对象所有非transient属性所对应的数据库表字段。

NoSql查询示例5 一 树结构的查询，对于Adjacency List模式存储的树结构数据表，利用NoSQL查询非常方便，例如如下数据库表格：
![image](tree.png)
查询B节点和D节点的所有子节点(含B和D节点本身)：
```Java
    TinyNet net = ctx.netLoad(TreeNode.class);
    Set<TreeNode> TreeNodes = net.findEntitySet(TreeNode.class,
        new Path("S+", TreeNode.class).where("id=? or id=?", "B", "D").nextPath("C*", TreeNode.class, "pid"));
    for (TreeNode node : TreeNodes)
      System.out.print(node.getId() + " ");
    输出: B D E F H I J K L 
```

查询F节点和K节点的所有父节点(不含F和K节点本身)：
```Java
    TinyNet net = ctx.netLoad(TreeNode.class);
    Set<TreeNode> TreeNodes = net.findEntitySet(TreeNode.class,
        new Path("S-", TreeNode.class).where("id='F' or id='K'").nextPath("P*", TreeNode.class, "pid"));
    for (TreeNode node : TreeNodes)
      System.out.print(node.getId() + " ");
    输出: B H A D 
```