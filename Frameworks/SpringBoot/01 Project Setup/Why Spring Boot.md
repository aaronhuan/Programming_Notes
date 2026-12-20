---
type: theory
---
# Spring Boot – Why It Exists

## The Problem: Traditional Spring Is Hard to Set Up

Building a traditional Spring application means handling a lot yourself before you write any real code:

- **JAR dependencies**: picking the right libraries and versions that work together
- **Configuration**: XML or Java config for beans, data sources, MVC, etc.
- **Server**: installing and configuring an external server (e.g. Tomcat) to deploy to
- **Actual application**: your business logic, the part you actually care about

## Spring Boot's Solution: Minimize Manual Configuration

- **Auto-configuration** based on property files and the JAR classpath
  - Example: if `spring-boot-starter-webmvc` is on the classpath, Boot sets up Spring MVC and an embedded Tomcat for you.
  - You can still override the defaults in `application.properties` / `application.yml`.
- **Helps resolve dependency conflicts** (Maven/Gradle)
  - "Starter" dependencies group related libraries, and Spring Boot manages compatible versions for you, so you usually don't specify version numbers.
  - The build tool (Maven/Gradle) grabs + downloads the JAR files at build time (nothing is downloaded or compiled at runtime)
- **Provides an embedded HTTP server** (Tomcat, Jetty, ...)
  - The project can run standalone because the server is packaged inside the app:
```bash
    java -jar mycoolapp.jar
```

  - It can also be deployed the traditional way: package it as a **WAR** file (just your app code, no server) and deploy it to an external server.

- **[[Spring Initializr]]** (start.spring.io) helps you start a Spring Boot project quickly: choose your build tool, Java version and dependencies, then download a ready-to-run project.

> [!note]
> Spring Boot *is* Spring. It doesn't replace the Spring Framework, it configures it for you. Under the hood it's still Spring Core, [[Dependency Injection]], Spring MVC, etc.

## To add
- WAR deployment: the main class must extend `SpringBootServletInitializer`

---
**Up:** [[SpringBoot Overview]] · **Next:** [[Maven & Project Structure]]
**Related:** [[Maven & Project Structure]] · [[pom.xml]] · [[Common Starters & Dependencies]] · [[Main Application Class]]
