---
type: theory
---
By default, when the application starts, all beans are initialized
- @Component, etc...

spring will create an instance of each and make them available

Lazy Initialization
Instead of creating all beans up front, we can specify lazy initialization

A bean will only be initialized in the following cases:
- needed for dependency injection
- or it is explicitly requested

Add the @Lazy annotation to a given class

Will turn tedious for a large number of classes if we want it all to be lazy

In `application.properties` file we can do
`spring.main.lazy-initialization=true`
Makes all beans lazy, including controller 
once access an rest endpoint, spring determines dependency and does the creation

advantages:
- only create objects as needed
- may help with faster startup time if large # of components

disadvantages:
- if web related components like @RestController, not created until request
- may not discover configuration issues until too late
- need to make sure enough memory for all beans once created


!!! by default Lazy is disabled
avoid premature optimization

## To add
- `@Lazy` can also go on `@Bean` methods and injection points, not just classes

---
**Prev:** [[Bean Lifecycle (@PostConstruct & @PreDestroy)]] · **Up:** [[SpringBoot Overview]] · **Next:** [[HTTP Headers & Methods]]
**Related:** [[Bean Lifecycle (@PostConstruct & @PreDestroy)]]
