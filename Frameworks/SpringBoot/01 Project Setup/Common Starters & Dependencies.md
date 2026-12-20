---
type: code
---
### Common Spring Boot backend dependencies

**Core**

- `spring-boot-starter-webmvc`: for building REST APIs. Includes Spring MVC, Jackson for JSON and an embedded Tomcat server.
- `spring-boot-starter-validation`: lets you check request data with annotations like `@NotNull`, `@Email` and `@Size`.

**Database**

- `spring-boot-starter-data-jpa`: JPA/Hibernate, so you can work with database tables as Java objects and write repository interfaces.
- A database driver: `postgresql`, `mysql-connector-j`, or `h2` (an in-memory database that's handy for development and tests).
- `flyway-core` or `liquibase-core`: version-controlled database schema changes (migrations).

**Security**

- `spring-boot-starter-security`: authentication and authorization.
- `spring-boot-starter-oauth2-resource-server`: for checking JWT tokens. Some projects use the `jjwt` library instead.

**Productivity**

- `lombok`: removes boilerplate like getters, setters and constructors (`@Data`, `@Builder`).
- `spring-boot-devtools`: restarts the app automatically while you develop.
- `mapstruct`: maps between entities and DTOs.

**Operations and docs**

- `spring-boot-starter-actuator`: health checks and metrics endpoints (`/actuator/health`).
- `springdoc-openapi-starter-webmvc-ui`: generates Swagger UI documentation for your API automatically.

**Testing**

- `spring-boot-starter-test`: comes with JUnit 5, Mockito, AssertJ and Spring's testing tools.
- `testcontainers`: runs real databases in Docker for integration tests.

**Other common ones, depending on the project:** `spring-boot-starter-data-redis` (caching), `spring-kafka` or `spring-boot-starter-amqp` (messaging), `spring-boot-starter-mail`, and `spring-boot-starter-webflux` (reactive or non-blocking apps).

## To add
- DevTools: how auto-restart works and how to enable it in your IDE

---
**Prev:** [[pom.xml]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Spring Initializr]]
**Related:** [[Why Spring Boot]] · [[pom.xml]] · [[JWT (JSON Web Token)]]
