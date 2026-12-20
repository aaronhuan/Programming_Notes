## JWT Family Tree
- **JWT** (JSON Web Token) — the generic term for the whole concept
- **JWS** (JSON Web Signature) — a JWT that is **signed** ✓
- **JWE** (JSON Web Encryption) — a JWT that is **encrypted** (different from signing)
- **Unsecured JWT** — technically allowed by the spec, has neither signature nor encryption

## JWT
HTTP is **stateless**- every request is independent, the server remembers nothing between requests.  So after you log in, the next request the server has no idea who you are. 

2 ways to solve this 

|                         | Sessions                                  | JWT                                                           |
| ----------------------- | ----------------------------------------- | ------------------------------------------------------------- |
| How                     | Stores "user X is logged in" in memory/DB | Server gives user a signed token, user sends it every request |
| Server Stores anything? | yes                                       | no                                                            |
| Good for mobile/APIs?   | not really                                | yes                                                           |

JWT is stateless, token itself contains all necessary information. 

---
JWT looks like a long string with 3 parts seperated by dots 
```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMiLCJpYXQiOjE3MDAwMDAwMDB9.abc123signature
      ↑ Header              ↑ Payload                                  ↑ Signature
```

Each part is just **Base64URL encoded** (not encrypted, just encoded — anyone can decode it):

**Header** — metadata about the token:


```json
{
  "alg": "HS256"
}
```

**Payload** — the actual data (called "claims"):


```json
{
  "sub": "user-uuid-123",
  "iat": 1700000000,
  "exp": 1700003600
}
```
- `sub` = subject (who this token is for, your userId)
- `iat` = issued at (when it was created)
- `exp` = expiration (when it expires)



**Signature** — this is the important part:
```text
HMAC_SHA256(base64url(header) + "." + base64url(payload), secretKey)
```

The server takes the header + payload and runs it through a **hashing** algorithm using a **secret key only the server knows**. This produces the signature. 

---

**Why the signature matters**

Since the payload is just Base64, anyone can decode and read it. But they **cannot fake a valid signature** without the secret key.

So if a hacker changes the payload to a different userId:

```json
{
  "sub": "admin-uuid-999",  // tampered!
  "exp": 9999999999
}
```

The signature won't match anymore. The server rejects it, since the Signature is based on hashing of the header + payload.
## JWS / Claims
### Claims
the **payload** of the token. Essentially a `Map` contains fields like `sub`(subject/user ID), `iat` (issued at), `exp` (expiration), and any custom fields you add.

### JWS 
**JSON Web Signature**. It's a JWT that has be *signed*, meaning it wraps the claims together with a verified signature. `Jws<Claims>` = "a signed token whose payload is a Claims object".

`parseSignedClaims()` (which returns `Jws<Claims>`) forces signature verification and rejects anything unsigned

## Dependencies / Setup

### pom.xml
```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.13.0</version>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.13.0</version>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.13.0</version>
    <scope>runtime</scope>
</dependency>
```

> [!note] jjwt version
> The code in these notes uses the **jjwt 0.12+ API** (0.13.0 is the latest release). In 0.11.x the names were different: `parserBuilder()` → `parser()`, `setSigningKey()` → `verifyWith()`, `parseClaimsJws()` → `parseSignedClaims()`, `getBody()` → `getPayload()`, `setSubject()/setIssuedAt()/setExpiration()` → `subject()/issuedAt()/expiration()`. If a project still uses 0.11.5, the old names apply.

No `@Bean` needed for JWT — `JwtService` is a `@Service` which Spring manages directly, and the key is built inside the constructor.

the dependencies exist as 
- `jjwt-api` = the interface
- `jjwt-impl` = the logic
- `jjwt-jackson` = the JSON translation

---
### Setup
`jwt.secret` is the key used during hashing, aka private password only server knows
	needs to be minimum 32 characters (256 bits)
	
`Keys.hmacShaKeyFor()` converts it into a format the JWT library can use for signing.

`HMAC-SHA256(header + payload, secretKey) -> signature`
`secretKey = jwt.secret converted to a key object`

set `secretkey` in `application.properties`:

```properties
jwt.secret=change-me-change-me-change-me-change-me
```
*note* `change-me...` is the 32 min string, ok for development

for production
```properties
jwt.secret=${JWT_SECRET}
```
`JWT_SECRET` = environment variable 
```bash
# set on computer/server, not any file in project
# must be at least 32 characters (the JwtService constructor rejects shorter secrets)
export JWT_SECRET=$(openssl rand -base64 48)
```

---
run this once at startup in the constructor
`this.key = Keys.hmacShaKeyFor(secret.getBytes(StandardCharsets.UTF_8));`

where is this ==`key`== used?
aforementioned [[JWT (JSON Web Token)#*My Code examples*]]

*note* validation also uses key
`parseToken` method is called 

```java
// this is the full method
public Jws<Claims> parseToken(String token) {
    return Jwts.parser()
        .verifyWith(key)           // validates signature
        .build()
        .parseSignedClaims(token); // checks expiration too
}

// this just calls the above
public String extractSubject(String token) {
    return parseToken(token).getPayload().getSubject();
}
```

So `extractSubject()` calls `parseToken()` internally. The validation happens inside `parseToken()` automatically — if the signature is invalid or token is expired it throws before even reaching `.getSubject()`.

---

**The chain is:**
```
extractSubject(token)
    ↓ calls
parseToken(token)         ← validation happens here
    ↓ if valid
.getPayload().getSubject() ← returns userId
```


## Usage of JWT
This token travels in the HTTP request header 
```
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIxMjMi...
```

frontend side you attach it to all api calls 
```javascript
const response = await fetch('http://localhost:4000/api/medications', {
    headers: {
        'Authorization': `Bearer ${token}`  // token from expo-secure-store
    }
});
```

on Spring Boot side `JwtAuthenticationFilter` intercepts every requests and reads it 

```java
String authHeader = request.getHeader("Authorization");
// pulls "Bearer eyJhbGci..." from the header
// strips "Bearer " prefix
// validates the token
// extracts userId
```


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