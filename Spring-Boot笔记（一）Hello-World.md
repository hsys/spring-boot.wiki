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

## 注解解析
@Configuration表明这是一个JavaConfig类，Spring Boot提倡基于Java的配置，去除xml配置文件，但是如果非得用配置文件的话，可以使用@ImportResource注解加载XML配置文件。

@EnableAutoConfiguration注解的作用在于让Spring Boot根据应用所声明的依赖来对Spring框架进行自动配置。

@ComponentScan扫描指定路径下的类，默认为当前包及其子包

@SpringBootApplication是一个组合注解，等价于@Configuration、@EnableAutoConfiguration、@ComponentScan
## 热部署
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <optional>true</optional>
    <version>${spring-boot.version}</version>
</dependency>
```
在Eclipse中保存一个修改的类就会触发重启，在IDEA中，需要重新构建工程（Build->Build Project）。
## 依赖管理
另外一种引入依赖的方式是继承spring-boot-starter-parent，使用Spring boot bom默认的配置，避免版本冲突
```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>1.5.1.RELEASE</version>
</parent>

<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
但是不是每个人都喜欢使用继承，或者已经有继承的parent存在了，那么可以通过设置scope为import导入
```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-parent</artifactId>
            <version>1.5.1.RELEASE</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```
## 应用打包
```xml
<build>
    <plugins>
        <!-- 打包成fat包 -->
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
            <version>1.4.3.RELEASE</version>
            <executions>
                <execution>
                    <goals>
                        <goal>repackage</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <mainClass>com.alibaba.boot.App</mainClass>
            </configuration>
        </plugin>
    </plugins>
</build>
```
引入spring-boot-maven-plugin插件，执行mvn package命令，打包成一个可执行的jar包，使用命令 java -jar 启动应用

