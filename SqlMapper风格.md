SQL写法10 - SqlMapper风格
在jSqlBox中，SqlMapper风格是与ActiveRecord合体的，这样可以将继承来的简单的CRUD操作、SqlMapper和其它业务方法统一到同一个实体类上去，达到贫血模型和充血模型合二为一的效果, 所以与MyBatis等工具将@SQL注解在接口方法上不同，jSqlBox是将@SQL注解在ActiveRecord的子类或抽象子类的方法上。
···
@Handler(MapListHandler.class)
@Sql("select * from users where name=? and address=?")
public List<Map<String, Object>> selectUsers(String name, String address) {
    return guess(name, address);
};
//主程序中：
List<Map<String, Object>> users = new User().selectUsers("Tom", "China");
···