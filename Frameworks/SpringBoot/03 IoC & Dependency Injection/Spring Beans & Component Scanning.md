---
type: mixed
---
Beans
A **Spring Bean** is simply an object (instance) that is created, configured, and managed by the Spring IoC Container.

`@Component` marks the class as a candidate for being managed as a Spring Bean. Spring detects it during component scanning and registers an instance in your container
```java
@Component
public class Engine {

    public void start() {
        System.out.println("Engine starting...");
    }
}
```

_Note: Beans can also be registered using `@Bean` inside a configuration class._

## Component Scanning
Spring scans java classes for special annotations 
- `@Component`, etc...
& auto register the beans in the spring container

**Default rule:** Spring scans the package of the main class (`@SpringBootApplication`) **and every package inside it**. It never scans upward (parent) or sideways (siblings).

- Main class: `SpringcoredemoApplication.java`
- Its package: `com.luv2code.springcoredemo` → scanned, along with everything under it
- Parent `com.luv2code` → not scanned
- Sibling `demo` → not scanned
![[Pasted image 20261218002329.png]]

### Common pitfall: classes outside the main package
If you put a class in `com.luv2code.util` (a sibling) or `edu.cmu.srs` (a different tree), Spring will **not** find it, even though `util` shares the `com.luv2code` prefix.

### Scanning extra packages
Default scanning is fine if everything is under one base package. To include others, list them explicitly:

```java
package com.luv2code.springcoredemo;

@SpringBootApplication(
    scanBasePackages = {"com.luv2code.springcoredemo",
                        "com.luv2code.util",
                        "edu.cmu.srs"}
)
public class SpringcoredemoApplication { ... }
```
With `scanBasePackages` you can point Spring at any package name, and it will scan that package and everything inside it. (The package you **list** can sit at any depth)

> [!warning] `scanBasePackages` replaces the default, so include your main package too.

## To add
- Stereotype annotations: `@Service`, `@Repository`, `@Controller` / `@RestController` as specializations of `@Component`

---
**Prev:** [[IoC & the Spring Container]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Dependency Injection]]
**Related:** [[Main Application Class]] · [[IoC & the Spring Container]] · [[@Bean and @Configuration]] · [[JwtService & JwtAuthenticationFilter]]
