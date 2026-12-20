---
type: mixed
---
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
JWT looks like a long string with 3 parts separated by dots 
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
**JSON Web Signature**. It's a JWT that has been *signed*, meaning it wraps the claims together with a verified signature. `Jws<Claims>` = "a signed token whose payload is a Claims object".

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
aforementioned [[JwtService & JwtAuthenticationFilter#Service]]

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

on Spring Boot side `JwtAuthenticationFilter` intercepts every request and reads it 

```java
String authHeader = request.getHeader("Authorization");
// pulls "Bearer eyJhbGci..." from the header
// strips "Bearer " prefix
// validates the token
// extracts userId
```

## To add
- Trade-offs: a token can't be revoked before it expires
- Refresh tokens
- Where to store tokens on the client

---
**Prev:** [[CORS]] · **Up:** [[Security Overview]] · **Next:** [[JwtService & JwtAuthenticationFilter]]
**Related:** [[Common Starters & Dependencies]] · [[JwtService & JwtAuthenticationFilter]] · [[Auth flow]]
