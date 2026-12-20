---
type: mixed
---
Bean Lifecycle
![[Pasted image 20261220122930.png]]

You can add custom code during bean initialization

- calling custom business logic methods
- Setting up handles to resources (db, sockets, file etc)

you can add custom code during bean desctruction
- calling custom business logic method
- clean up handles to resources (db, sockets, files etc)

using @PostConstruct we can write custom initialization code once the bean has been constructed


we can do similar thing for destroy method using @PreDestroy

```java
import jakarta.annotation.PostConstruct; // Spring Boot 3+: jakarta, not javax
import jakarta.annotation.PreDestroy;
import org.springframework.stereotype.Component;

@Component
public class CricketCoach implements Coach {
	
	public CricketCoach(){
		System.out.println("In constructor: " + getClass().getSimpleName());
	}
	
	@PostConstruct
	public void doMyStartupStuff(){
		System.out.println("In doMyStartupStuff(): " + getClass().getSimpleName());	
	}
	
	@PreDestroy
	public void doMyCleanupStuff(){
		System.out.println("in doMyCleanupStuff(): " + getClass().getSimpleName());
	}
}
```

**Note** **For "prototype" scoped beans, Spring does not call the destroy method. Gasp!**
_The client code must clean up prototype-scoped objects and release expensive resources that the prototype bean(s) are holding._


---
**Prev:** [[Bean Scopes]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Lazy Initialization]]
**Related:** [[Bean Scopes]] · [[Lazy Initialization]]
