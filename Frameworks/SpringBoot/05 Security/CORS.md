---
type: mixed
---
## Origin
Browsers have a built in security rule - webpage can only make API requests to the same **origin** it was loaded from.

**Origin**= protocol + domain + port:
`https://myapp.com:3000  →  protocol: https, domain: myapp.com, port: 3000`

e.g. 
React app is: `https://myapp.com`. 
It can only call APIs at `https://myapp.com`. When trying to call 
`https://api.myapp.com`
or
`http://localhost:4000`

the browser blocks it. For simple requests the browser still **sends** the request, but stops your JavaScript from **reading** the response unless the server allows that origin. Only preflighted requests (see `OPTIONS` below) are stopped before they reach the server.

## CORS
Cross-Origin Resource Sharing - not security threat itself, but mechanism that relaxes the same-origin policy in a controlled way.

When browser makes a cross origin request it adds an `Origin` header:
`Origin: http://localhost:8081`

The Spring Boot server responds with 
```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: *
```
browser reads these headers & decides whether to allow the response through to your app.

> [!note]
> CORS is a **browser rule** -- it only applies to browsers. Mobile apps e.g. React Native apps aren't browsers- native apps can call any API freely with no CORS restriction.

## OPTIONS
preflight `OPTIONS` - "cheap" way to ask for permission first before sending the request. 

The server responds to `OPTIONS` without doing anything. 
If allowed, browser sends the real request.
if not allowed, the browser blocks it before any data changes 

`OPTIONS` preflight is sent for requests that aren't "simple", i.e. when any condition in the table below applies. It's not based on side effects: a simple POST (e.g. a form submit) changes data *without* a preflight.
You never manually send `OPTIONS`, the browser does it

| Condition                     | Example                          |
| ----------------------------- | -------------------------------- |
| Method is not GET/POST/HEAD   | PUT, DELETE, PATCH               |
| Content-Type is not standard  | `application/json`               |
| Custom headers present        | `Authorization`, any `X-` header |

if the preflight `OPTIONS` request is blocked (e.g. rejected with a 401 by an auth rule), all the api requests above fail even if you allow methods like PUT, DELETE, PATCH.
With `.cors(...)` enabled in Spring Security, `CorsFilter` answers the preflight itself, before authentication runs, so the preflight never reaches your controller. Spring checks `allowedMethods` against the method in `Access-Control-Request-Method` (the real request's method), not against `OPTIONS`.

```
User triggers an action in your app (e.g. taps "Add Medication")
        ↓
Browser automatically sends OPTIONS preflight first
        ↓
Server responds to OPTIONS
        ↓
Browser checks the response headers
        ↓
Either sends the real request OR blocks it
```

What an OPTIONS request looks like:
```
OPTIONS /api/medications
Origin: http://localhost:8081
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Authorization, Content-Type
```

What the server's response looks like:
```
HTTP/1.1 200 OK
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, PUT, DELETE, OPTIONS
Access-Control-Allow-Headers: *
```

HEAD, `Content-Type` and `X-` headers are explained in [[HTTP Headers & Methods]].

## CORS Configuration Code Example

```java

@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("*"));           // any origin allowed
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS")); // listing OPTIONS is harmless but not required (see OPTIONS above)
    config.setAllowedHeaders(List.of("*"));           // any header allowed (including Authorization)

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);  // apply to all routes
    return source;
}

```

> [!warning] `*` origins
> `setAllowedOrigins(List.of("*"))` is fine for development. It can't be combined with `setAllowCredentials(true)`; for that, use `setAllowedOriginPatterns`. In production, list your real origins.

set the CORS into the security chain
```java
.cors(cors -> cors.configurationSource(corsConfigurationSource()))
```


---
**Prev:** [[SecurityConfig]] · **Up:** [[Security Overview]] · **Next:** [[JWT (JSON Web Token)]]
**Related:** [[@Bean and @Configuration]] · [[HTTP Headers & Methods]] · [[Spring Security Pipeline]] · [[SecurityConfig]]
