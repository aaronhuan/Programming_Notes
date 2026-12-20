Project Object Model file: POM file

Configuration file for your project (~ "shopping list" for Maven)


**pom.xml** includes info that you entered at Spring Initializr (Project metadata)

![[Pasted image 20261213233619.png]]


Simple example:
![[Pasted image 20261213233942.png]]


Project coordinates 
used for uniquely identifying your project

also may be referred as GAV
Group ID, Artifiact ID< version ID
```
<groupId></groupId>
<artifactId></artifactId>
<version></version>
<packaging></packaging>
<name></name>
```

![[Pasted image 20261213234239.png]]
**Note:** your project's own `<version>` is required (unless inherited from a parent POM). For **dependencies**, the version is optional when a parent/BOM manages it (e.g. `spring-boot-starter-parent`); otherwise it's recommended, to make the project repeatable (devops)


How to find Dependency Coordinates/GAV

1. Visit project page (spring.io, hibernate.org)
2. visit https://central.sonatype.com (easiest/one-stop shop)


Springboot Starters - a collection of Maven dependencies (Compatible versions)
will automatically populate a collection of dependencies 
e.g. 
`spring-boot-starter-webmvc` = Spring-webmvc, tomcat, json/jackson, ...


at the bottom there's Spring Boot Maven plugin 
used to package JAR or WAR archive file and can easily use plugin to easily run the application 
![[image 20261214162625.png]]
*Note: red = Maven already installed*




**`pom.xml` is build config, and Maven reads it.** It answers "how do I build this project?": which libraries to download, which Java version to compile for, and how to package the JAR. Once the JAR is built, Maven's job is done.
- **`application.properties` is runtime config, and Spring reads it when the app starts.** It answers "how should the app behave while it runs?": which database to connect to, which port to use, and what JWT secret to use.



Project Object Model
the whole configuration file for a Maven project. Maven reads it to know how to build your app.

- **Project identity:** `groupId`, `artifactId` and `version`, which together uniquely name your project.
- **Dependencies:** the libraries your code needs. Maven downloads them, plus everything _they_ depend on (transitive dependencies).
- **Parent POM:** Spring Boot projects usually inherit from `spring-boot-starter-parent`. It picks compatible versions for hundreds of libraries, so you usually don't write version numbers yourself.
- **Build plugins:** tools that run during the build, like compiling, running tests and packaging. `spring-boot-maven-plugin` packages your app into a runnable JAR.
- **Properties:** settings like the Java version (`<java.version>21</java.version>`).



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