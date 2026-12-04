# Product CRUD — Beginner's Guide

A Spring Boot product management app with **login/registration**, a **server-rendered web UI**, and a **JSON REST API**, backed by PostgreSQL.

---

## 1. TL;DR

It is **one Java application** that does two jobs at once:

| Job | What the browser/client sees | Handled by |
|---|---|---|
| Web app (server-rendered pages) | HTML pages: product list, add/edit form, login | `WebController` + Thymeleaf templates |
| REST API (pure backend) | JSON at `/api/products` | `ProductController` |

There is **no separate frontend project**. The "frontend" is HTML templates and CSS that live inside this Java project and are rendered/served by it.

---

## 2. Frontend vs Backend — what the Java is actually doing

**Short answer: Java here is 100% backend.** It never runs in the browser and never touches the DOM.

### What is NOT Java
- `src/main/resources/templates/*.html` — Thymeleaf templates. These look like normal HTML but contain `th:each`, `th:text`, `th:href` attributes. Spring fills them in on the server, and the browser receives plain finished HTML. This is the modern successor to JSP (this project does **not** use JSP — there are no `.jsp` files).
- `src/main/resources/static/` — plain static assets (compiled Bootstrap CSS from SCSS, JS). Served untouched, like any web server.

### What IS Java doing (the backend)
Java handles: routing, authentication, business rules, validation, database access.

```
Browser                          Server (Java)                              PostgreSQL
   |                                |                                          |
   |  GET /                        |                                          |
   |------------------------------->| WebController.showProductList()          |
   |                                |   -> ProductService (business logic)    |
   |                                |   -> ProductRepository (Spring Data JPA)|
   |                                |   ------------------------------------->| SQL: SELECT ...
   |                                |   <-------------------------------------| rows
   |                                |   template = "product-list"             |
   |  <--- finished HTML (Thymeleaf rendered)                               |
   |                                |                                          |

   Postman / curl                       |
   |  GET /api/products                |
   |------------------------------->| ProductController (returns Product objects)
   |  <--- JSON (Spring auto-serializes)
```

Two annotations create the difference between the two jobs:

```java
@Controller        // returns a *view name* ("product-list") → Thymeleaf renders HTML
public class WebController { ... }

@RestController    // @Controller + @ResponseBody → returns *objects* → JSON
@RequestMapping("/api/products")
public class ProductController { ... }
```

---

## 3. The layers — the classic Spring MVC pipeline

Every request flows down exactly this stack. Each layer knows only the one below it:

```
controller/   → reads HTTP request (paths, params, body), calls service
service/      → business logic, transactions (@Transactional)
repository/   → database access. Extends JpaRepository; Spring writes the SQL
entity/       → JPA classes mapped 1:1 to DB tables (Product, User)
```

Concrete examples from this codebase:

| Layer | File | Notable code |
|---|---|---|
| Entry point | `ProductCrudApplication.java` | `@SpringBootApplication` + `main()` — starts the embedded Tomcat server on :8080 |
| Entity | `entity/Product.java` | `@Entity`, `@Id @GeneratedValue` → `product` table |
| Entity | `entity/User.java` | `@Entity @Table(name="users")`, implements Spring Security's `UserDetails` |
| Repository | `repository/ProductRepository.java` | `extends JpaRepository<Product, Long>` + **derived query methods**: `findByName(...)`, `findByPriceBetween(...)` — Spring translates method names into SQL, no SQL written |
| Service | `service/ProductService.java` | CRUD logic, pagination |
| Service | `service/UserService.java` | `registerUser()` (BCrypt-hashes password, checks duplicate email), `loadUserByUsername()` (used at login) |
| Controller | `controller/ProductController.java` | REST: `POST/GET/PUT/DELETE /api/products` |
| Controller | `controller/WebController.java` | Pages: `/`, `/add`, `/edit/{id}`, `/register`, `/login`, `/price-range` |
| Config | `config/SecurityConfig.java` | Which URLs are public vs. login-required; form login; logout |
| Config | `config/PasswordEncoderConfig.java` | BCrypt `PasswordEncoder` bean |
| Config | `exception/GlobalExceptionHandler.java` | Turns thrown exceptions into clean HTTP error responses |

**DI (dependency injection):** classes are tagged `@Service` / `@Component` so Spring creates them ("beans") and hands them in via constructor or `@Autowired`. You never `new ProductService()`.

---

## 4. Where is the configuration?

Three places, in order of importance:

### a) `src/main/resources/application.properties` (the main one)
```properties
# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/productdb
spring.datasource.username=postgres
spring.datasource.password=1234
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
spring.jpa.hibernate.ddl-auto=update   # auto-create/update tables from @Entity classes (dev only!)
spring.jpa.show-sql=true               # print every SQL statement to the console

# Thymeleaf (template engine)
spring.thymeleaf.cache=false           # re-read templates on every request while developing
spring.thymeleaf.prefix=classpath:/templates/
spring.thymeleaf.suffix=.html
```
(Most tutorials use `application.yml` — same content, different syntax. This project uses the older `.properties` format.)

### b) `pom.xml` — Maven build file
Declares dependencies and plugins:
- `spring-boot-starter-web` — embedded Tomcat + MVC
- `spring-boot-starter-data-jpa` — Hibernate + Spring Data
- `spring-boot-starter-security` — auth/authz (login filter, protection of URLs)
- `spring-boot-starter-thymeleaf` + `thymeleaf-layout-dialect` — page rendering & layouts
- `spring-boot-starter-validation` — `@NotBlank`, `@Email`, `@Size` on entities
- `postgresql` driver
- `libsass-maven-plugin` — compiles `static/scss/` → `static/css/` at build time
- Java **24**, Spring Boot **3.4.5**

### c) Java `@Configuration` classes (code as config)
`SecurityConfig`, `PasswordEncoderConfig` — declared with `@Bean` methods instead of properties.

---

## 5. Project structure (classic Maven layout)

```
product-crud/
├── pom.xml                               ← dependencies + build config
├── src/
│   ├── main/
│   │   ├── java/com/tobedeveloper/productcrud/
│   │   │   ├── ProductCrudApplication.java     ← entry point
│   │   │   ├── entity/         Product, User
│   │   │   ├── repository/     ProductRepository, UserRepository
│   │   │   ├── service/        ProductService, UserService
│   │   │   ├── controller/     ProductController (REST), WebController (pages)
│   │   │   ├── config/         SecurityConfig, PasswordEncoderConfig
│   │   │   └── exception/      GlobalExceptionHandler
│   │   └── resources/
│   │       ├── application.properties          ← config
│   │       ├── templates/                      ← Thymeleaf pages (the "frontend")
│   │       │   ├── layout/ (top, footer, breadcrumb)
│   │       │   ├── product-list.html  product-form.html  confirm-product.html
│   │       │   ├── login.html  register.html  access-denied.html  error.html
│   │       └── static/                           ← CSS/SCSS/JS served to the browser
│   └── test/java/                              ← tests
```

Every Spring Boot app built by Spring Initializr or Maven has exactly this shape — learn it once, recognize it everywhere.

---

## 6. Java pattern: classic **server-rendered MVC monolith**

This is the traditional web-architecture lineage:

```
JSP (2000s)  →  Thymeleaf (2010s–today)      ← this project is here
      ↓                                    ↓
   one Java app renders HTML inside itself,
   page-by-page, full browser reload per action
```

Key markers of this variant:
- Templates return **view names** ("product-list"), not JSON — for the web UI
- **Form-based login** with HTTP session + cookies (`JSESSIONID`), `SecurityContextHolder` — server keeps your login state
- Forms POST full pages; after submit, server redirects + flashes a message (`redirect:/`)
- `ddl-auto=update` — Hibernate creates/updates tables from entities (great for learning, not for production)
- One deployable jar: `./mvnw spring-boot:run` → everything on `localhost:8080`

### The API side shows the next direction
The `/api/products` REST controller (JSON in/out) exists **alongside** the pages. That's the classic growth path of these tutorial projects:

```
Phase 1 (this project):  monolith — pages + REST API in one app
Phase 2:                 drop the templates, keep only /api/** → pure backend
                         frontend becomes a separate SPA (React/Vue) or mobile app
Phase 3:                 replace form-login/session with JWT/OAuth2 for the API
```

Common evolution steps you'd expect after this stage:
1. **JWT / OAuth2** instead of session-cookie auth (APIs called by non-browsers)
2. **Flyway/Liquibase** migrations instead of `ddl-auto=update`
3. **Docker** (`Dockerfile`) + a real Postgres container
4. **Tests** (`src/test` already has the starter test) — unit tests for services, `@SpringBootTest` for end-to-end
5. **SpringDoc/OpenAPI** — auto-generated API docs
6. Splitting the app: `product-api` (REST) + `product-web` (pages) as two services

---

## 7. Run it

```bash
# 1. database
psql -c "CREATE DATABASE productdb;"

# 2. start (requires Java 24 + Maven wrapper)
./mvnw spring-boot:run
```

Then:
- `http://localhost:8080/` → product list page (redirects to `/login` first — everything except `/register`, `/login`, `/css/**` requires auth)
- `http://localhost:8080/register` → create an account (role: USER)
- `http://localhost:8080/api/products` → JSON API

### Gotchas to know
- **`/api/**` is blocked by login** (`anyRequest().authenticated()` in `SecurityConfig`). The README's raw `curl` examples will get a redirect to login. To test the API without a browser session, either log in first (cookies) or add `.requestMatchers("/api/**").permitAll()`.
- **DB password is hardcoded** in `application.properties` — fine for learning, never commit real credentials.
- The app prints all SQL to the console (`show-sql=true`) — the easiest way to "see" what the repository layer actually does.
- `src/main/resources/node_modules/` is a committed copy of Bootstrap's source — ignorable. The build compiles `static/scss/` into `static/css/` automatically.
- **DELETE via the UI is a plain GET** (`/delete/{id}` in `WebController`) — works, but not RESTful; the API side correctly uses `DELETE /api/products/{id}`.
