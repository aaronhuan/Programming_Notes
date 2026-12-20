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