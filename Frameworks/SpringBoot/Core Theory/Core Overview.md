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


Inversion of control (IoC) is the big idea of handing over the responsibility of creating and managing objects to an external system (Spring).

Why?
We want to separate the responsibility of creating objects from the responsibility of using them.
Without Spring IoC there is **Tight coupling**, **Harder testing**, **Harder maintenance**
e.g.
```java
public class Car {
    private Engine engine = new Engine();
}
```
This car is directly responsible for creating its engine
If you want to change the engine you may need to modify the Car class itself
(This is ok in small classes/projects but a pain in the ass in complex large projects)


The Spring Container is essentially the manager responsible for implementing IoC (object factory).
- Creates objects (Beans).
- Stores/references and manages those objects.
- Handles their dependencies.
- Manages their lifecycle.
	|~the central place Spring uses to keep track of the objects your application needs


Primary functions:
- Create and manage objects (*Inversion of Control*)
- Inject object dependencies (*Dependency Injection*)

Configured presently through
java annotations
java source code



Dependency Injection (DI) - one way Spring implements IoC.
**DI = Providing an object with the dependencies it needs instead of having it create them itself.**
Example: A Car requires an Engine.

```java
@Component
public class Car {

    private final Engine engine;

    public Car(Engine engine) {
        this.engine = engine;
    }
}
```

What happens:

1. Spring registers an Engine Bean.
    
2. Spring sees that Car requires an Engine.
    
3. Spring finds a matching Engine Bean in its container.
    
4. Spring injects (provides) that Engine through the constructor.

## @Autowired

Marks an injection point and tells Spring: "fill this in with a matching bean from the container" (matched by type).

With a single constructor it's unnecessary. Details: [[@Autowired]]



Constructor Injection
- have required dependencies
- generally recommended as first choice 
**the dependency is set _during_ construction**
```java
@RestController
public class DemoController {
    private final Coach coach;

    public DemoController(Coach coach) {  
    // Spring passes the bean when creating the object
        this.coach = coach;
    }
}
```

what spring does in the background:
`DemoController controller = new DemoController(cricketCoach);`  // coach set right here



Setter Injection
- Use when have optional dependencies
- if dependency is not provided, app can provide reasonable default logic
**the dependency is set _after_ construction**
```java 
@RestController
public class DemoController {
    private Coach coach;  // can't be final

    @Autowired  
    // required here; Spring calls this setter after creating the object
    public void setCoach(Coach coach) {
        this.coach = coach;
    }
}
```

What spring does in the background:
```java  
DemoController controller = new DemoController(); 
// construction done, coach not set yet

controller.setCoach(cricketCoach);  // set afterward, so final isn't allowed
```



Field Injection 
==🔴Not Recommended for usage, only for knowledge when encounter in legacy code==
```java
public class DemoController {

    @Autowired
    private Coach coach;  // no constructor, no setter
}
```


Spring auto wiring
used during dependency injection in spring

spring will look for class match (matches by type: class or interface )
spring will inject it automatically, hence autowire


Beans
A **Spring Bean** is simply an object (instance) that is created, configured, and managed by the Spring IoC Container.

`@Component` marks the class as a candidate for being managed as a Spring Bean. Detect it during component scanning and register an instance in your container
```java
@Component
public class Engine {

    public void start() {
        System.out.println("Engine starting...");
    }
}
```

_Note: Beans can also be registered using_ _`@Bean`_ _inside a configuration class._



Bean Lifecycle
![[Pasted image 20261220122930.png]]

You can add custom code during bean initialization

- calling custom business logic methods
- Setting up handles to resources (db, sockets, file etc)

you can add custom code during bean desctruction
- calling custom business logic method
- clean up handles to resources (db, sockets, files etc)