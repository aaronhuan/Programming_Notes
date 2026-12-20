---
type: code
---
Part of [[Dependency Injection]]. Marks an **injection point** and tells Spring: "fill this in with a bean from the container." Matching is **by type**.

> [!note]
> The classes involved must be beans (`@Component` or `@Bean`), or Spring doesn't know they exist.

## When is it needed?

| Injection point | `@Autowired`? |
|---|---|
| Constructor, class has **1** constructor | Not needed (since Spring 4.3) |
| Constructor, class has **2+** constructors | Needed on the one Spring should use |
| Setter | Needed |
| Field | Needed |

## Multiple constructors

```java
@Component
public class Human {
    private Planet planet;

    public Human() { }                  // ignored by Spring

    @Autowired                          // "use THIS one"
    public Human(Planet planet) {
        this.planet = planet;
    }
}
```

- No `@Autowired` on any → Spring uses the **no-arg** constructor (dependencies stay `null`)
- No no-arg constructor either → error
- Unused constructors still work with `new`, but that instance is **not** Spring-managed

## Injection is per class

Each class declares its own needs at its own injection points. `Engine`'s constructors have no effect on how `Car` receives it.

```java
@Component
public class Car {
    private final Engine engine;
    private GPS gps;

    public Car(Engine engine) {             // only constructor, auto-used
        this.engine = engine;
    }

    @Autowired(required = false)            // skip if no GPS bean exists
    public void setGps(GPS gps) {
        this.gps = gps;
    }
}
```

1. Spring builds `Engine` (using Engine's own constructor rules)
2. Spring builds `Car`, passing in the finished `Engine`

## Mental model
- **Dependency** (`Engine`): a bean in the container, doesn't know who uses it
- **Class that needs it** (`Car`): declares the need at its injection points
- **Spring**: matches them up
- One bean can be injected into many classes

## `required = false`
If no matching bean exists, skip the injection instead of failing. The value may be `null`.

## Next
- [[@Qualifier]] / [[@Primary]]: multiple beans of the same type
- [[@Bean and @Configuration]]: define beans manually


---
**Prev:** [[Dependency Injection]] · **Up:** [[SpringBoot Overview]] · **Next:** [[@Qualifier]]
**Related:** [[Dependency Injection]] · [[@Qualifier]] · [[@Primary]]
