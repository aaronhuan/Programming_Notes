---
type: mixed
---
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
Spring auto wiring is used during dependency injection in spring: spring will look for class match (matches by type: class or interface) and inject it automatically, hence autowire.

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

## To add
- Why field injection is not recommended: the field can't be `final`, it hides dependencies, and unit tests need reflection to set it

---
**Prev:** [[Spring Beans & Component Scanning]] · **Up:** [[SpringBoot Overview]] · **Next:** [[@Autowired]]
**Related:** [[IoC & the Spring Container]] · [[@Autowired]] · [[Passwords & Hashing]] · [[JwtService & JwtAuthenticationFilter]]
