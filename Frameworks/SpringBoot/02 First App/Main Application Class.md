---
type: code
---
This class is created automatically by Spring Initializr

```java
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication //this annotation = this is a springboot app
public class MycoolappApplication {
	public static void main(String[] args) {
		SpringApplication.run(MycoolappApplication.class, args); 
		// SpringApplication.run <= bootstrap the Spring Boot app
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

Component scanning details: [[Spring Beans & Component Scanning#Component Scanning]]


---
**Prev:** [[Spring Initializr]] · **Up:** [[SpringBoot Overview]] · **Next:** [[REST Controller]]
**Related:** [[Why Spring Boot]] · [[Spring Initializr]] · [[IoC & the Spring Container]] · [[Spring Beans & Component Scanning]]
