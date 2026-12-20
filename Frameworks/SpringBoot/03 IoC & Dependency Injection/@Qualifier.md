---
type: code
---
When using Autowiring, you may have many `@Component` classes implementing the same interface
so to tell Spring which specific component to use, use @qualifier

with ambiguity spring will give this error
```
Parameter 0 of constructor in __ required a single bean, but 4 were found:
- baseballCoach
- cricketCoach
- tennisCoach
- trackCoach
```

so be specific use `@Qualifier("[insert bean id]")`
bean id = same name as class, first char lower case

in constructor injection
```java
@RestController
public class DemoController {

	private final Coach myCoach;
	
	@Autowired
	public DemoController(@Qualifier("cricketCoach") Coach theCoach){
		myCoach = theCoach;
	}

}
```

in setter injection
```java

@RestController
public class DemoController {

	private Coach myCoach;
	
	@Autowired
	public void setCoach(@Qualifier("cricketCoach") Coach theCoach){
		myCoach = theCoach;
	}

}
```

## To add
- Bean names for `@Bean` methods (the method name) and custom names with `@Component("name")`

---
**Prev:** [[@Autowired]] · **Up:** [[SpringBoot Overview]] · **Next:** [[@Primary]]
**Related:** [[@Autowired]] · [[@Primary]]
