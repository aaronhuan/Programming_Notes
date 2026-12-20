---
type: mixed
---
## Filter 
before any request reaches your controller, it passes through a series of filters. 
each filter can either:
- pass the request through to the next filter
- reject request & return a response immediately (e.g. 401 Unauthorized)

A filter is just a Java class that runs code before and/or after every HTTP request- a standard Java web concept called a **Servlet Filter**.

```java
public interface Filter {
    void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException;
}
```
parameters
- `request` - incoming HTTP request object. Contains everything about the request: headers, body, URL, method etc.
- `response` - outgoing HTTP response. Can write to this directly if you reject the request early (e.g. send back a 401).
- `filterChain` - **this is the object that represents the rest of the filters**. It's basically a reference to "everything that comes after me in the chain."


The key line is `filterChain.doFilter()` - that's what passes the request to the next filter in the chain.

## Filter Chain
Just the ordered list of all filters.  Spring Security has many built in filters. Can add custom ones. 

`FilterChain` itself is an interface  
```java
public interface FilterChain {
    void doFilter(ServletRequest request, ServletResponse response)
        throws IOException, ServletException;
}
```
You never manually call a filter yourself e.g. `Filter 2`
Spring automatically calls `Filter 2` after `Filter 1` is finished

-> `FilterChain` is ==not== made by the developer. Spring Boot registers your filters (`Filter` beans / `FilterRegistrationBean`s) with the servlet container (Tomcat); on each request the container builds the chain and **passes it in as a method argument** to `doFilter` (this is not dependency injection)

*so you just use `FilterChain` and `FilterChain.doFilter(request, response)`*

### Define order/chain of filters (generic)
register filters as beans with an order number:
```java
@Bean
public FilterRegistrationBean<ApiKeyFilter> apiKeyFilter() {
    FilterRegistrationBean<ApiKeyFilter> bean = new FilterRegistrationBean<>();
    bean.setFilter(new ApiKeyFilter());
    bean.setOrder(1); // runs first
    return bean;
}

@Bean
public FilterRegistrationBean<LoggingFilter> loggingFilter() {
    FilterRegistrationBean<LoggingFilter> bean = new FilterRegistrationBean<>();
    bean.setFilter(new LoggingFilter());
    bean.setOrder(2); // runs second
    return bean;
}
```
*LoggingFilter / ApiKeyFilter* are just filters defined [[Spring Security Pipeline#Filter]]

Lower number = runs first. Spring reads and builds the chain in that order automatically.

> [!warning] Don't register the same filter twice
> Spring Boot automatically registers every `Filter` **bean** (e.g. a `@Component` filter) in the main chain. If `ApiKeyFilter` is also a `@Component`, `new ApiKeyFilter()` above creates a *second* instance and the filter is registered twice. Either drop `@Component` and use `new`, or inject the bean as in the code example below.
> This is also why `JwtAuthenticationFilter` is **not** a `@Component`: as a bean it would also be auto-registered in the main chain, outside Spring Security.

### OncePerRequestFilter
In some scenarios a regular `Filter` can run **more than once** on the same request. For example Spring's error handling internally forwards the request again which can trigger filters a second time.

For a JWT filter this would be a problem:
```
Request comes in
    ↓
JwtFilter runs → validates token ✓ sets SecurityContextHolder
    ↓
Something causes an internal forward
    ↓
JwtFilter runs AGAIN on the same request → unnecessary, wasteful, potentially buggy
```

`OncePerRequestFilter` guarantees your filter runs ==at most once== per request

What it looks like vs regular `Filter`:
Regular `Filter`:

```java
public class JwtFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException {
        // your logic
        chain.doFilter(request, response);
    }
}
```

`OncePerRequestFilter`:

```java
public class JwtFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain chain)
        throws IOException, ServletException {
        // your logic
        chain.doFilter(request, response);
    }
}
```

Three differences:

- `implements Filter` → `extends OncePerRequestFilter`
- `doFilter` → `doFilterInternal`
- Parameters are already `HttpServletRequest`/`HttpServletResponse` instead of generic `ServletRequest`/`ServletResponse` — no casting needed


--- 
### Filter Chains
There are actually 2 filter chains 
1. Main servlet filter chain - run by the servlet container (Tomcat); Spring Boot registers general filters into it (via `FilterRegistrationBean` or `Filter` beans), handles everything
2. Spring Security filter chain - lives ==inside== one filter of the main chain: a `DelegatingFilterProxy` named `springSecurityFilterChain`, which hands off to Spring Security's `FilterChainProxy` / `SecurityFilterChain`. Only handles security


|               | Main Chain               | Spring Security Chain                       |
| ------------- | ------------------------ | ------------------------------------------- |
| Managed by    | Servlet container (filters registered by Spring Boot) | Spring Security                             |
| Register with | `FilterRegistrationBean` | `addFilterBefore/After` in `SecurityConfig` |
| Handles       | Everything               | Only security                               |
| Lives         | Top level                | Inside main chain as one filter             |

Custom Filters have 2 separate paths depending on what they do:
1. General filters (logging, compression etc.) [[Spring Security Pipeline#Define order/chain of filters (generic)]]
2. Security filters (JWT, API key etc.) <- separate dependency

```java
// registered via addFilterBefore in SecurityConfig
// lives in the SPRING SECURITY chain
.addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
```

![[Pasted image 20260321140905.png]]

### Filter Order


```
Request from internet
        ↓
Main filter chain (servlet container)
  ├── CharacterEncodingFilter
  ├── FormContentFilter
  ├── your LoggingFilter (if you added one via FilterRegistrationBean)
  └── SpringSecurityFilterChain  ← one filter in the main chain
            ↓
        Spring Security inner chain
          ├── CorsFilter          ← CORS handled here, inside security
          ├── JwtAuthenticationFilter  ← yours, added via addFilterBefore
          ├── UsernamePasswordAuthenticationFilter
          ├── ExceptionTranslationFilter
          └── AuthorizationFilter
                    ↓
              Your controller
```

---

## *My Code example* 

```java
// Filter 1
@Component
public class ApiKeyFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain filterChain)
        throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String apiKey = httpRequest.getHeader("X-API-KEY");

        if (apiKey == null || !apiKey.equals("mysecretkey")) {
            HttpServletResponse httpResponse = (HttpServletResponse) response;
            httpResponse.setStatus(401);
            return; // dies here
        }

        filterChain.doFilter(request, response); // baton pass to LoggingFilter
    }
}


// Filter 2
@Component
public class LoggingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain filterChain)
        throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;
        System.out.println("incoming request: " + httpRequest.getRequestURI());

        filterChain.doFilter(request, response); // baton pass to next filter/controller

        System.out.println("outgoing response: " + httpRequest.getRequestURI());
    }
}


// Registration in a config class
@Configuration
public class FilterConfig {

    @Bean
    public FilterRegistrationBean<ApiKeyFilter> apiKeyFilter(ApiKeyFilter apiKeyFilter) {
        FilterRegistrationBean<ApiKeyFilter> bean = new FilterRegistrationBean<>();
        bean.setFilter(apiKeyFilter);  // Spring injects it because of @Component
        bean.setOrder(1);
        return bean;
    }

    @Bean
    public FilterRegistrationBean<LoggingFilter> loggingFilter(LoggingFilter loggingFilter) {
        FilterRegistrationBean<LoggingFilter> bean = new FilterRegistrationBean<>();
        bean.setFilter(loggingFilter); // Spring injects it because of @Component
        bean.setOrder(2);
        return bean;
    }
}
```

---
## Dependencies
### pom.xml
```xml
<dependency> 
	<groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-starter-security</artifactId> 
</dependency>
```

## To add
- 401 vs 403 and who returns them (`ExceptionTranslationFilter`, `AuthenticationEntryPoint`, `AccessDeniedHandler`)

---
**Prev:** [[Passwords & Hashing]] · **Up:** [[Security Overview]] · **Next:** [[SecurityConfig]]
**Related:** [[@Bean and @Configuration]] · [[SecurityConfig]] · [[CORS]] · [[JwtService & JwtAuthenticationFilter]] · [[Auth flow]]
