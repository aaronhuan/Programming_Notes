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

## To add
- `@RestController` = `@Controller` + `@ResponseBody`
- `@GetMapping` is shorthand for `@RequestMapping(method = GET)`
- How the return value becomes the response body
- How to run the app and reach `localhost:8080/`

---
**Prev:** [[Main Application Class]] · **Up:** [[SpringBoot Overview]] · **Next:** [[Application Properties]]
