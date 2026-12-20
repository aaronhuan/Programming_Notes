This class is created automatically by Spring Initializr

```java
@SpringBootApplication //this annotation = this is a springboot app
public class MycoolappApplication {
	public static void main(String[] args) {
		SpringApplication.run(MycoolappApplication.class, args); 
		// SpringApplication.run <= bootstrap the Spring Boot app
	}
}
```



# Component Scanning
Spring scans java classes for special annotations 
- `@Component`, etc...
& auto register the beans in the spring container

Notice in your main class that SpringInitialzr automatically created 

```java
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class WhateverYouNamedYourProject {
	
	public static void main(String[] args) {
		SpringApplication.run(WhateverYouNamedYourProject.class, args); 
		//bootstraps your Spring Boot application
	}
}
```

`@SpringBootApplication` is composed of

| Annotation                 | Description                                                                              |
| -------------------------- | ---------------------------------------------------------------------------------------- |
| `@EnableAutoConfiguration` | Enables Spring Boot's auto-configuration support                                         |
| `@ComponentScan`           | Enables component scanning of the current package and recursively scans its sub-packages |
| `@SpringBootConfiguration` (a specialized `@Configuration`) | Lets you register extra beans with `@Bean` or import other configuration classes         |
|                            |                                                                                          |

## Component Scanning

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