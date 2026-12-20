---
type: code
---
```java
@RestController  // <= Set up rest Controller
public class FunRestController {
	
	// expose "/" that returns "Hello World"
	@GetMapping("/")   // <= Handle HTTP GET requests
	public String sayHello() {
		return "Hello World!";
	}
}

```


---
**Prev:** [[Main Application Class]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Application Properties]]
