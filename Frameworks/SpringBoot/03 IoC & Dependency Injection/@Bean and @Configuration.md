---
type: code
---
`@Configuration` marks a class as a place where you define beans yourself, using `@Bean` methods, instead of letting Spring find them through `@Component` scanning.

e.g.
```java
@Configuration
public class SportConfig {

    @Bean
    public Coach swimCoach() {
        return new SwimCoach();  // you create the object; Spring manages it as a bean
    }
}
```
The bean's name is the **method name** (`swimCoach`), not the class name.

`@Component` only works on classes **you wrote**. `@Configuration` + `@Bean` is for when you can't or don't want to add an annotation to the class:

- **Third-party classes**: you can't put `@Component` on a library class (e.g. an AWS `S3Client`, `RestTemplate`, `ObjectMapper`), but you can create one in a `@Bean` method.
- **Custom setup**: when the object needs settings, builder calls or logic before it's ready:
```java
@Bean
public S3Client s3Client() {
    return S3Client.builder()
            .region(Region.US_EAST_1)
            .build();
}
```
- **Keeping config in one place**: related beans are defined together instead of being spread across many annotated classes.

**What `@Configuration` itself adds**

- It tells Spring "this class holds bean definitions," and Spring picks it up during component scanning (it's a `@Component` too).
- If one `@Bean` method calls another, Spring makes sure you get the **same singleton bean**, not a new object each call.

> [!tip]  
> Use `@Component`/`@Service` for your own classes, and `@Configuration` + `@Bean` for third-party objects or anything that needs custom setup.


---
**Prev:** [[@Primary]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Bean Scopes]]
**Related:** [[Spring Beans & Component Scanning]] · [[Bean Scopes]] · [[Passwords & Hashing]] · [[Spring Security Pipeline]] · [[SecurityConfig]] · [[CORS]]
