---
type: code
---
## *My Code examples*
#### Service
In `JwtService.java`
```java
package com.aaronhuang.medintel.security;

  
// jjwt library (3rd party JWT library)
import io.jsonwebtoken.Claims; // Claims type (payload object)

import io.jsonwebtoken.Jws; // Jws<Claims> wrapper type

import io.jsonwebtoken.Jwts; // main utility class (parser() and builder())

import io.jsonwebtoken.security.Keys; //utility to convert string secret into SecretKey object

//Spring framework
import org.springframework.beans.factory.annotation.Value; // @Value("${...}") property placeholder

import org.springframework.stereotype.Service; // @Service annotation

  
// Java standard library
import javax.crypto.SecretKey; //SecretKey interface/type

import java.time.Instant; //modern java time

import java.nio.charset.StandardCharsets; //gives StandardCharsets.UTF_8 for encoding secret string

import java.util.Date; //older java date time - jjwt requires Date 

  

@Service
public class JwtService {
    private final SecretKey key;
    private final long expirationSeconds;

    public JwtService(@Value("${jwt.secret}") String secret,
                      @Value("${jwt.expiration-seconds:3600}") long expirationSeconds) {
        if (secret == null || secret.isBlank() || secret.length() < 32) {
            throw new IllegalStateException("jwt.secret must be at least 32 characters");
        }

        this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));
        this.expirationSeconds = expirationSeconds;
    }

  /*
  "parse" = analyze 
	1. create Jws parser builder object 
	2. add the secret signing key to the object 
	3. build the object
	4. "parse" the JWS token with the object
	   ^* split token into 3 parts  
		* verifies signature is correct given the other 2 parts + key -> throws if not  
		* checks exp & throws  
		* returns Jws<Claims> if everything passes 
  */
    public Jws<Claims> parseToken(String token) {
        return Jwts.parser()
            .verifyWith(key)
            .build()
            .parseSignedClaims(token);
    }

  
    public String extractSubject(String token) {
        return parseToken(token).getPayload().getSubject();
    }

  
    public String generateToken(String subject) {
        Instant now = Instant.now();
        Instant expiresAt = now.plusSeconds(expirationSeconds);
        return Jwts.builder()
            .subject(subject)
            .issuedAt(Date.from(now))
            .expiration(Date.from(expiresAt))
            .signWith(key)
            .compact();
    }
}
```

Once you have `Jws<Claims>` you can pull out any data from claims (shown in `extractSubject()`)
```java
Jws<Claims> parsed = parseToken(token);

parsed.getPayload().getSubject();           // "user123" - the user ID
parsed.getPayload().getExpiration();        // Date object of when it expires
parsed.getPayload().getIssuedAt();          // Date object of when it was created
parsed.getPayload().get("email");           // any custom field you added
parsed.getPayload().get("role");            // e.g. "ADMIN"
```


--- 
#### Filter
```java
package com.aaronhuang.medintel.security;

import io.jsonwebtoken.JwtException;

import jakarta.servlet.FilterChain;

import jakarta.servlet.ServletException;

import jakarta.servlet.http.HttpServletRequest;

import jakarta.servlet.http.HttpServletResponse;

import org.springframework.http.HttpHeaders;

import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;

import org.springframework.security.core.context.SecurityContextHolder;

import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;

import org.springframework.web.filter.OncePerRequestFilter;

  

import java.io.IOException;

import java.util.Collections;

  

public class JwtAuthenticationFilter extends OncePerRequestFilter {
    private final JwtService jwtService;

	//inject jwtService
    public JwtAuthenticationFilter(JwtService jwtService) {
        this.jwtService = jwtService;
    }

	//Override the doFilterInternal (OncePerRequestFilter version of doFilter )
    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)

        throws ServletException, IOException {
        //request & response already HttpServlets so no need to typecast 
  
		//get the header (metadata)      
        String authHeader = request.getHeader(HttpHeaders.AUTHORIZATION);
  
		// no header/no jwt -> skip
        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }
		
		//has header & starts with Bearer = jwt 
        String token = authHeader.substring(7).trim();
        //remove the "Bearer " part so only left with actual jwt

        if (token.isEmpty()) { //empty -> skip
            filterChain.doFilter(request, response); //pass it to the next filter
            return;
        }

        try {
	        //if there is no one authenticated already
            if (SecurityContextHolder.getContext().getAuthentication() == null) {
                String subject = jwtService.extractSubject(token); //get the user
                if (subject != null && !subject.isBlank()) { // if the subject is valid
	                //set the subject
                    UsernamePasswordAuthenticationToken authentication =
                        new UsernamePasswordAuthenticationToken(subject, null, Collections.emptyList());
                    authentication.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));

              SecurityContextHolder.getContext().setAuthentication(authentication);

                }
            }
        } catch (JwtException ex) {
            SecurityContextHolder.clearContext();
        }
        
        
        filterChain.doFilter(request, response);
    }
}
```
no `@Service` b/c it gets manually instantiated and registered in the securityconfig

Why do we pass it to the next filter instead of rejecting the request if there is no JWT token/malformed?
this filter isn't meant to reject, just to note the user. Also not all requests need authentication via JWT (i.e. signup/login)


##### `UsernamePasswordAuthenticationToken`
takes 3 arguments
```java
new UsernamePasswordAuthenticationToken(
    subject,                   // who they are (your user ID/email)
    null,                      // credentials (password) - null because JWT already proved identity
    Collections.emptyList()    // their roles/permissions e.g. ADMIN, USER
)
```
`Collections.emptyList()` - b/c no roles currently

##### `SecurityContextHolder`
Similar to a white board, blank per request.
A global-ish thread unique object  (no need to instantiate it)

```
SecurityContextHolder
└── SecurityContext
    └── Authentication
        ├── principal   (who they are - your subject/userID)
        ├── credentials (password - null in JWT case)
        └── authorities (roles/permissions - empty list in your case)
```

```
SecurityContextHolder.getContext().getAuthentication() 
// SecurityContextHolder → getContext() → getAuthentication() 
// the holder            → the whiteboard → what's written on it
```
set the data from ==`UsernamePasswordAuthenticationToken`== as context authentication for the request

The `details` field is just a **bag of extra context about the HTTP request itself** — not about the user, but about _how and where_ the request came from:
```
details
├── remoteAddress  → "192.168.1.1"   (user's IP)
└── sessionId      → "abc123"        (their session ID if any)
```

`WebAuthenticationDetailsSource().buildDetails(request)` just reaches into the raw HTTP request and pulls out the IP and session ID, then packages them into a `WebAuthenticationDetails` object.
Useful for:
```
- **Audit logging** — "user123 logged in from IP 192.168.1.1"
- **Security monitoring** — detecting suspicious IP changes mid-session
- **Debugging** — tracing exactly where a request came from
```


---
**Prev:** [[JWT (JSON Web Token)]] · **Up:** [[Security Overview]] · **Next:** [[Auth flow]]
**Related:** [[Application Properties]] · [[Spring Beans & Component Scanning]] · [[Dependency Injection]] · [[Spring Security Pipeline]] · [[SecurityConfig]] · [[JWT (JSON Web Token)]]
