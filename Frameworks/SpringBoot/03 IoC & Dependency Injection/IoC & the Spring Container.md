---
type: theory
---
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

≈ the central place Spring uses to keep track of the objects your application needs


Primary functions:
- Create and manage objects (*Inversion of Control*)
- Inject object dependencies (*Dependency Injection*)

Configured presently through
java annotations
java source code

## To add
- Older projects also configure the container with XML

---
**Prev:** [[Application Properties]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Spring Beans & Component Scanning]]
**Related:** [[Main Application Class]] · [[Spring Beans & Component Scanning]] · [[Dependency Injection]]
