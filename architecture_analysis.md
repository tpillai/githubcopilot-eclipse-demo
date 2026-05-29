# Project Architecture Analysis

## Checklist
- Read key files (pom.xml, `DemoApplication.java`, `GreetingController.java`, templates, `application.properties`) — done
- Describe high-level architecture and layers
- Explain request handling flow step-by-step
- Identify important files and extension points
- Provide build/run instructions and suggestions for improvements

## High-level summary
- Type: Spring Boot web application (Maven)
- Java version: 17 (declared in `pom.xml`)
- Spring Boot version: 3.1.4 (parent POM)
- Template engine: Thymeleaf (`spring-boot-starter-thymeleaf`)
- Web stack: Spring MVC with embedded Tomcat (`spring-boot-starter-web`)

This is a small server-side rendered MVC application where controllers return view names and Thymeleaf templates render HTML.

## Project layout (important paths)
- `src/main/java/com/example/demo/DemoApplication.java` — Spring Boot entry point (annotated `@SpringBootApplication`).
- `src/main/java/com/example/demo/controller/GreetingController.java` — MVC controller with `GET /` and `POST /greet` handlers.
- `src/main/resources/templates/index.html` — form view for entering a name.
- `src/main/resources/templates/greeting.html` — greeting view that uses the model attribute `name`.
- `src/main/resources/application.properties` — app properties (`spring.thymeleaf.cache=false`, `server.port=8080`).
- `pom.xml` — project dependencies and build plugin (`spring-boot-maven-plugin`).

## MVC / Request flow (step-by-step)
1. Browser requests GET `/` → DispatcherServlet routes to `GreetingController.index()`.
2. Controller returns view name `index` → Thymeleaf resolves `classpath:/templates/index.html` and renders HTML.
3. User submits the form (POST `/greet`) with `name` parameter.
4. DispatcherServlet routes POST `/greet` to `GreetingController.greet(...)`.
5. Controller reads `name` via `@RequestParam`, adds it to `Model` (`model.addAttribute("name", name)`), and returns view name `greeting`.
6. Thymeleaf renders `greeting.html` with `${name}` available and sends HTML response.

## How Thymeleaf integration works
- Spring Boot auto-configures `SpringTemplateEngine` and a `ThymeleafViewResolver` when `spring-boot-starter-thymeleaf` is on the classpath.
- View names returned from controllers map to files in `classpath:/templates/` by default.

## Build and run
From project root `/Users/sunithasoman/Tejas/training`:

Maven run (development):
```
mvn spring-boot:run
```

Package and run jar:
```
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
```

Open http://localhost:8080 to test the app.

## Extension points / Suggestions
- Add a `service` layer (`@Service`) to separate business logic from controllers.
- Add persistence with `spring-boot-starter-data-jpa` and a datasource to store names or other entities.
- Add input validation (Bean Validation, `@Valid`) for form fields.
- Add static assets under `src/main/resources/static` for CSS/JS.
- Add unit and integration tests (`@WebMvcTest`, `@SpringBootTest`).
- Enable Thymeleaf cache in production by removing `spring.thymeleaf.cache=false` or setting it to `true`.

## Tests / Quick checks
- Manual: start app and verify GET `/` and POST `/greet` behave as expected.
- Add automated controller tests with `@WebMvcTest(GreetingController.class)` to assert view names and model attributes.

## Notes and gotchas
- Current app is synchronous and very small — it's ideal as a learning/demo project.
- Spring Boot auto-configuration hides wiring details (DispatcherServlet, view resolvers, embedded server).
- Keep `spring.thymeleaf.cache=false` only in development; enable caching for production for better performance.

---
Generated on: 2026-05-29
