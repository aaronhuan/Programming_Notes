---
type: mixed
---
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

## To add
- Singleton = one instance per Spring container (not the GoF Singleton pattern), so it must be thread-safe

---
**Prev:** [[@Bean and @Configuration]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Bean Lifecycle (@PostConstruct & @PreDestroy)]]
**Related:** [[@Bean and @Configuration]] · [[Bean Lifecycle (@PostConstruct & @PreDestroy)]]
