### Configuration 
jDialects need Java6 or above, put below in pom.xml：
```
	<dependency>  
		<groupId>com.github.drinkjava2</groupId>  
		<artifactId>jdialects</artifactId>  
		<version>1.0.7</version> 
	</dependency>
```
Or download "jdialects-x.x.x.jar" from [Maven central](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22jdialects%22)  

The first demo:  
```
import com.github.drinkjava2.jdialects.Dialect;
public class Demo{
  public static void main(String[] args) {
    System.out.println(Dialect.Oracle12cDialect.paginAndTrans(3, 10,
                "select concat('a','b','c'), current_time() from user_tb"));
    }
}
```
output:  
select 'a'||'b'||'c', current_timestamp from user_tb offset 20 rows fetch next 10 rows only