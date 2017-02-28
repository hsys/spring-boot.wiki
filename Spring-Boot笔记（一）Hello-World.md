## 引入Spring boot的依赖
```xml
<properties>
    <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    <java.version>1.8</java.version>
    <spring-boot.version>1.5.1.RELEASE</spring-boot.version>
</properties>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>${spring-boot.version}</version>
</dependency>
```
## 创建Main方法
```java
@Controller
@Configuration
@EnableAutoConfiguration
@ComponentScan
public class App {

    public static void main( String[] args ){
        SpringApplication.run(App.class,args);
    }

    @RequestMapping("/")
    @ResponseBody
    public String helloWorld(){
        return "Hello World";
    }

}
```
## 启动服务
创建好了main方法之后，执行改方法即可启动服务，在浏览器中访问http://localhost:8080/将出现Hello World，这样我简单的web服务就完成了。



