Default scope of a bean is singleton
basically create 1 instance (bean), cache, and for dependency injections reference the same bean in cache

when writing a component you can also explicitly define the scope
```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_SINGLETON)
public class CricketCoach implements Coach {...}
```

Additional Spring Bean Scopes
`@Scope(ConfigurableBeanFactory.SCOPE_[Insert])`: only `SCOPE_SINGLETON` and `SCOPE_PROTOTYPE` exist on `ConfigurableBeanFactory`.
Web scopes use `WebApplicationContext.SCOPE_REQUEST` / `SCOPE_SESSION` / `SCOPE_APPLICATION`, or the shortcuts `@RequestScope` / `@SessionScope` / `@ApplicationScope`. Any scope can also be given as a string, e.g. `@Scope("prototype")`, `@Scope("websocket")`.

|Scope|Description|
|---|---|
|**singleton**|Create a single shared instance of the bean. Default scope.|
|**prototype**|Creates a new bean instance for each container request.|
|**request**|Scoped to an HTTP web request. Only used for web apps.|
|**session**|Scoped to an HTTP web session. Only used for web apps.|
|**application**|Scoped to a web app ServletContext. Only used for web apps.|
|**websocket**|Scoped to a web socket. Only used for web apps.|

`@Configuration` marks a class as a place where you define beans yourself, using `@Bean` methods, instead of letting Spring find them through `@Component` scanning.

i.e.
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