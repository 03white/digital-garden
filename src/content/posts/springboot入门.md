---
title: Spring Boot 入门笔记
description: 从零理解 Spring Boot：它解决了什么问题、项目怎么搭、常用注解和三层架构、配置文件、REST 接口与数据库访问，以及新手最容易踩的坑。
pubDate: 2026-12-01
tags: [Java, SpringBoot, backend]
draft: false
---

Spring Boot 是 Java 后端最常用的框架之一。这篇笔记按「先跑起来，再理解原理」的顺序整理，适合刚接触 Java Web 的同学。

## 一、Spring Boot 到底是什么

一句话：**Spring Boot 是 Spring 的“自动装配 + 开箱即用”版本。**

早期的 Spring 项目要写大量 XML 来配置数据源、事务、MVC、JSON 转换等，一个能跑起来的 Web 项目往往要先配半天。Spring Boot 做了三件事：

1. **自动配置**：根据你引入的依赖，自动帮你配好常用的 Bean。
2. **起步依赖（starter）**：一个依赖带进一整套相关库，不用自己对齐版本。
3. **内嵌服务器**：内置 Tomcat，打成 jar 直接 `java -jar` 就能运行，不需要单独装 Tomcat。

所以 Spring Boot 不是替代 Spring，而是在 Spring 之上做了一层约定优于配置的封装。

## 二、创建第一个项目

### 方式 1：Spring Initializr（推荐新手）

打开 [start.spring.io](https://start.spring.io/)，选择：

- Project：Maven
- Language：Java
- Spring Boot：3.x
- Java：17 或 21
- Dependencies：**Spring Web**

点击 Generate 下载解压，用 IDEA 打开即可。

### 方式 2：IDEA 新建

`File -> New -> Project -> Spring Boot`，勾选 Spring Web，IDEA 会调用 Initializr 生成同样的结构。

### 项目结构

```text
demo/
├── pom.xml
└── src/main/
    ├── java/com/example/demo/
    │   ├── DemoApplication.java   # 启动类
    │   ├── controller/            # 接收请求
    │   ├── service/               # 业务逻辑
    │   ├── repository/            # 数据访问
    │   └── entity/                # 数据库实体
    └── resources/
        └── application.yml        # 配置文件
```

启动类长这样，`main` 方法运行它，服务就起来了：

```java
@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

默认端口是 `8080`，访问 `http://localhost:8080` 出现 Whitelabel 页面就说明启动成功。

## 三、核心注解

先记住这几个，入门足够用了。

| 注解 | 作用 |
| --- | --- |
| `@SpringBootApplication` | 启动类组合注解，包含配置、自动配置、组件扫描 |
| `@RestController` | 标记控制器，返回值直接作为 JSON 响应 |
| `@RequestMapping` | 映射 URL 前缀 |
| `@GetMapping` / `@PostMapping` | 映射具体请求方法 |
| `@PathVariable` | 取路径上的参数，如 `/books/1` 中的 `1` |
| `@RequestParam` | 取查询参数，如 `?page=2` |
| `@RequestBody` | 把请求体 JSON 转成对象 |
| `@Service` | 标记业务层 Bean |
| `@Repository` | 标记数据访问层 Bean |
| `@Configuration` | 标记配置类 |
| `@Bean` | 在配置类里手动注册一个 Bean |

> `@RestController` = `@Controller` + `@ResponseBody`。如果只想返回页面而不是 JSON，用 `@Controller`。

## 四、依赖注入：为什么不用 new

Spring 的核心是 IoC 容器：对象由容器创建和管理，需要时通过构造器传进来。

```java
@Service
public class BookService {

    private final BookRepository repository;

    // 只有一个构造器时，@Autowired 可以省略
    public BookService(BookRepository repository) {
        this.repository = repository;
    }
}
```

**推荐构造器注入**，而不是字段注入（`@Autowired` 写在字段上）。原因：

- 依赖是 `final` 的，不可变，更安全；
- 单元测试时可以直接 `new BookService(mockRepo)`；
- 依赖太多时，构造器参数会很明显地提醒你“这个类职责太重了”。

## 五、配置文件

Spring Boot 支持 `application.properties` 和 `application.yml`，二选一即可，YAML 层次更清晰，现在更常用。

```yaml
server:
  port: 8080

spring:
  application:
    name: demo
  datasource:
    url: jdbc:mysql://localhost:3306/demo?useSSL=false&serverTimezone=Asia/Shanghai
    username: root
    password: 123456
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

logging:
  level:
    com.example.demo: debug
```

### 多环境配置

可以按环境拆成多个文件：

```text
application.yml          # 公共配置
application-dev.yml      # 开发环境
application-prod.yml     # 生产环境
```

在 `application.yml` 里指定启用哪个：

```yaml
spring:
  profiles:
    active: dev
```

启动时也可以临时覆盖：

```bash
java -jar demo.jar --spring.profiles.active=prod
```

### 读取自定义配置

```yaml
app:
  upload-path: /data/uploads
```

```java
@Component
@ConfigurationProperties(prefix = "app")
public class AppProperties {
    private String uploadPath;
    // getter / setter
}
```

配置类需要 `getter/setter`，用 Lombok 的 `@Data` 也行。

## 六、写一个完整的 REST 接口

下面用「图书管理」做一个最小闭环，包含 Controller、Service、Repository 和实体类。

### 1. 实体类

```java
@Entity
@Table(name = "book")
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String title;
    private String author;

    // getter / setter 省略，实际项目可用 Lombok @Data
}
```

### 2. Repository

继承 `JpaRepository` 就自带增删改查，不需要写实现：

```java
public interface BookRepository extends JpaRepository<Book, Long> {

    // 方法名即查询：where author = ?
    List<Book> findByAuthor(String author);
}
```

### 3. Service

```java
@Service
public class BookService {

    private final BookRepository repository;

    public BookService(BookRepository repository) {
        this.repository = repository;
    }

    public List<Book> findAll() {
        return repository.findAll();
    }

    public Book findById(Long id) {
        return repository.findById(id)
                .orElseThrow(() -> new IllegalArgumentException("图书不存在：" + id));
    }

    public Book create(Book book) {
        return repository.save(book);
    }

    public void delete(Long id) {
        repository.deleteById(id);
    }
}
```

### 4. Controller

```java
@RestController
@RequestMapping("/api/books")
public class BookController {

    private final BookService service;

    public BookController(BookService service) {
        this.service = service;
    }

    @GetMapping
    public List<Book> list() {
        return service.findAll();
    }

    @GetMapping("/{id}")
    public Book detail(@PathVariable Long id) {
        return service.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Book create(@RequestBody Book book) {
        return service.create(book);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        service.delete(id);
    }
}
```

### 5. 测试

```bash
# 查询
curl http://localhost:8080/api/books

# 新增
curl -X POST http://localhost:8080/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Spring Boot 实战","author":"张三"}'
```

## 七、数据库怎么选

入门阶段建议先用 **H2 内存数据库**，不装 MySQL 也能跑通：

```xml
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

```yaml
spring:
  datasource:
    url: jdbc:h2:mem:demo
    driver-class-name: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: update
```

换成 MySQL 时，把依赖换成 `mysql-connector-j`，改 `url`、`username`、`password` 即可。

国内项目也常用 **MyBatis / MyBatis-Plus**，它更贴近手写 SQL 的习惯。选型上没有绝对优劣：

- 想快速 CRUD、少写 SQL：Spring Data JPA。
- 想完全掌控 SQL、复杂查询多：MyBatis-Plus。

## 八、统一返回与全局异常

真实项目里不会直接把实体类返回给前端，通常包一层统一响应：

```java
public record ApiResponse<T>(int code, String message, T data) {

    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(0, "success", data);
    }

    public static <T> ApiResponse<T> fail(String message) {
        return new ApiResponse<>(-1, message, null);
    }
}
```

再用 `@RestControllerAdvice` 统一处理异常：

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ApiResponse<Void> handleBadRequest(IllegalArgumentException e) {
        return ApiResponse.fail(e.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ApiResponse<Void> handleException(Exception e) {
        return ApiResponse.fail("服务器内部错误");
    }
}
```

参数校验可以引入 `spring-boot-starter-validation`，在 DTO 上加 `@NotBlank`、`@Min` 等注解，再用 `@Valid` 触发。

## 九、自动配置是怎么生效的

入门可以先记住结论，不必立刻深挖：

1. 启动类上的 `@SpringBootApplication` 开启了自动配置。
2. Spring Boot 会读取各个 starter 里的 `AutoConfiguration` 类。
3. 这些类上通常有 `@ConditionalOnClass`、`@ConditionalOnMissingBean` 等条件注解。
4. 只有“类路径上有某个依赖、且用户没有自己定义 Bean”时，自动配置才生效。

所以当你引入了 `spring-boot-starter-web`，它发现类路径里有 Spring MVC 和 Jackson，就自动帮你配好了 DispatcherServlet、JSON 转换器等。

想确认哪些自动配置生效了，启动时加参数：

```bash
java -jar demo.jar --debug
```

## 十、打包与部署

```bash
# 打包，跳过测试
mvn clean package -DskipTests

# 运行
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

`pom.xml` 里必须保留 `spring-boot-maven-plugin`，否则打出来的 jar 缺少启动类和依赖，无法直接运行：

```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

## 十一、新手常见坑

- **端口被占用**：`Port 8080 was already in use`，改 `server.port` 或结束占用进程。
- **404**：检查 `@RequestMapping` 路径、类是否在启动类同包或子包下（默认只扫描启动类所在包）。
- **返回的是对象但不是 JSON**：用了 `@Controller` 却忘了 `@ResponseBody`，直接换 `@RestController`。
- **改了代码没生效**：引入 `spring-boot-devtools` 可以自动重启，但生产环境不要带。
- **`ddl-auto: update` 用在生产**：它不会删数据，但也不适合做正式迁移，生产建议用 Flyway / Liquibase。
- **循环依赖**：两个 Bean 互相注入。优先重构职责，而不是靠 `@Lazy` 硬解。
- **Lombok 编译报错**：IDEA 要装 Lombok 插件并开启 annotation processing。
- **时区/编码问题**：数据库连接串加上 `serverTimezone`，响应编码默认 UTF-8，一般无需额外配置。

## 十二、建议的学习路线

1. 用 Spring Initializr 跑通 Hello World。
2. 写一个带 `@RestController` 的 CRUD 接口，先用内存 List 存数据。
3. 接入 H2 + JPA，理解 Entity、Repository、Service、Controller 的分层。
4. 加统一返回、全局异常、参数校验。
5. 换成 MySQL，用 Postman 或 curl 调通全部接口。
6. 学一点 MyBatis-Plus，对比 JPA 的差异。
7. 再往后是拦截器、AOP、事务、Redis、Spring Security、Docker 部署。

## 总结

Spring Boot 的入门门槛其实不在语法，而在**理解约定**：依赖怎么引、Bean 怎么管、配置放哪里、请求怎么流转。先把一个最小 CRUD 跑通，再逐个替换和扩展，比一上来啃自动配置源码有效得多。

一句话记住它：**引入 starter，写好注解，配置放 yml，剩下的交给自动配置。**
