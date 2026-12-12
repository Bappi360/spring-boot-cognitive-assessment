**GitHub Repository:** `<paste your repo URL here>`

# Spring Boot Cognitive Skills Assessment

---

## Q1. Framework Basics (Main Class)

**Errors**
1. `@SpringBootApplication` is missing, so auto-configuration and component scanning are not enabled.
2. The imports for `SpringApplication` and `SpringBootApplication` are missing, so the code does not compile.
3. `args` is not passed to `run()`. This compiles, but command-line arguments are lost.

**Why it fails:** without the annotation, Spring does not create the application's beans. A web application typically fails because there is no `ServletWebServerFactory` bean.

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```

---

## Q2. Annotation: Stereotypes

**Errors**
1. `OrderService` is marked `@Repository`. It holds business logic, so it should be `@Service`.
2. `OrderRepository` has no stereotype annotation, so it is not registered as a bean. Startup fails with `UnsatisfiedDependencyException`, caused by `NoSuchBeanDefinitionException`.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;

    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public List<Order> findAll() {
        return orderRepository.findAll();
    }
}

@Repository
public class OrderRepository {
    public List<Order> findAll() {
        return new ArrayList<>();
    }
}
```

---

## Q3. Dependency Injection

**Error:** a `NullPointerException` is thrown at `gateway.init()`, wrapped in a `BeanCreationException`.

**Why:** field injection happens *after* the constructor runs, so `gateway` is still `null` inside the constructor.

**Fix 1: constructor injection**

```java
@Service
public class PaymentService {

    private final PaymentGateway gateway;

    public PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
        gateway.init();
    }
}
```

**Fix 2: lifecycle callback**

```java
@Service
public class PaymentService {

    @Autowired
    private PaymentGateway gateway;

    @PostConstruct   // jakarta.annotation.PostConstruct
    public void init() {
        gateway.init();
    }
}
```

---

## Q4. Dependency Injection: Ambiguity

**Exception:** `NoUniqueBeanDefinitionException`, wrapped in `UnsatisfiedDependencyException`.

**Cause:** two beans implement `Notifier` (`emailNotifier` and `smsNotifier`), and Spring cannot decide which one to inject.

**Fix 1: `@Primary`** marks the default bean.

```java
@Primary
@Component
public class EmailNotifier implements Notifier {
    public void send(String msg) { /* email */ }
}
```

**Fix 2: `@Qualifier`** selects a bean by name.

```java
public AlertService(@Qualifier("smsNotifier") Notifier notifier) {
    this.notifier = notifier;
}
```

---

## Q5. IoC: Bean Configuration

**Violation:** `ReportService` creates its own dependency with `new AppConfig().dataSource()` instead of receiving it from the container.

**Why this creates multiple instances:** `new AppConfig()` is a plain Java object, not the container-managed (CGLIB-proxied) configuration bean. Every call to `run()` therefore creates a new `HikariDataSource` that Spring does not manage. This bypasses singleton scope and lifecycle management and can waste database connections.

**Fix:** inject the bean.

```java
@Service
public class ReportService {

    private final DataSource dataSource;

    public ReportService(DataSource dataSource) {
        this.dataSource = dataSource;
    }

    public void run() {
        // use dataSource
    }
}
```

The `HikariDataSource` also needs a JDBC URL and credentials. In Spring Boot, these can be set with `spring.datasource.*` properties, letting Boot create the bean.

---

## Q6. JPA: Entity Mapping

**Errors**
1. The semicolon is missing after `private String email`.
2. There is no `@Id`, and every JPA entity needs a primary key.
3. The imports (`jakarta.persistence.*`) are missing.

**Improvements:** add `@GeneratedValue` so the ID is generated automatically, and add getters and setters.

```java
import jakarta.persistence.*;

@Entity
public class Student {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Integer age;   // needed by the query in Q7

    @Column(name = "email")
    private String email;

    public Student() {}

    // getters and setters
}
```

---

## Q7. JPA: Repository

**Errors**
1. A class cannot `extend` an interface. The repository must be an interface.
2. `JpaRepository` needs two type arguments: the entity type and the ID type.
3. `findByNameAndAge` needs two parameters, but only `name` is given.
4. The method has no body, which is not allowed in a non-abstract class.
5. The `Student` entity in Q6 has no `age` field. If it is the same entity, the field must be added.

```java
@Repository   // optional for Spring Data interfaces
public interface StudentRepository extends JpaRepository<Student, Long> {

    List<Student> findByNameAndAge(String name, Integer age);
}
```

---

## Q8. JDBC

**Problems**
1. **SQL injection:** `city` is concatenated directly into the SQL string.
2. **Resource leak:** `Connection`, `Statement` and `ResultSet` are never closed.

**Safe JDBC**

```java
public List<String> getNames(String city) throws SQLException {
    String sql = "SELECT name FROM users WHERE city = ?";
    List<String> names = new ArrayList<>();

    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement stmt = conn.prepareStatement(sql)) {

        stmt.setString(1, city);

        try (ResultSet rs = stmt.executeQuery()) {
            while (rs.next()) {
                names.add(rs.getString("name"));
            }
        }
    }
    return names;
}
```

**With `JdbcTemplate`**

```java
public List<String> getNames(String city) {
    return jdbcTemplate.queryForList(
        "SELECT name FROM users WHERE city = ?", String.class, city);
}
```

---

## Q9. REST API: Controller

**Errors**
1. `@Controller` is used without `@ResponseBody`, so Spring tries to resolve a view instead of writing JSON.
2. `id` lacks `@PathVariable`. Spring treats it as an optional request parameter, so it is `null` for `/api/users/5`.
3. `user` lacks `@RequestBody`. Spring binds it from form or query parameters, so the JSON body is ignored and the fields stay empty.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public User create(@RequestBody User user) {
        return userService.save(user);
    }
}
```

---

## Q10. REST API: HTTP Semantics and Error Handling

**Problems**
1. `findById(id).get()` throws `NoSuchElementException` for a missing product, giving `500` instead of `404 Not Found`.
2. `POST /delete/{id}` puts a verb in the URI and uses the wrong method. It should be `DELETE /api/products/{id}`.
3. Delete returns `200 OK` with a text message even if the product does not exist. It should return `204 No Content` on success and `404` if missing.

```java
@RestController
@RequestMapping("/api/products")
public class ProductController {

    private final ProductRepository repo;

    public ProductController(ProductRepository repo) {
        this.repo = repo;
    }

    @GetMapping("/{id}")
    public ResponseEntity<Product> get(@PathVariable Long id) {
        return repo.findById(id)
                   .map(ResponseEntity::ok)
                   .orElse(ResponseEntity.notFound().build());
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        if (!repo.existsById(id)) {
            return ResponseEntity.notFound().build();
        }
        repo.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```
