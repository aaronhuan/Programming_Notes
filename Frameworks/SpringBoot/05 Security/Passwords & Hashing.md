---
type: mixed
---
>Never store plain text passwords
>Hacker would know everyone's passwords, or worse, access to a person's email, bank, everything

## Hashing & Encryption

|          | Hashing             | Encryption                      |
| -------- | ------------------- | ------------------------------- |
| One-Way? | ✓ yes, irreversible | ✗ no, can be decrypted          |
| Use case | Passwords           | Sending sensitive data securely |
| Example  | BCrypt              | HTTPS, AES                      |

Hashing is **one-way on purpose**, we only need to verify not know the password.

## BCrypt
A basic hash function like MD5 is fast, unsalted and deterministic
Same input = Same output
-> Dangerous b/c hackers use **rainbow tables** (pre-computed list of common passwords & their hashes)

BCrypt solves this 
1. Salting - before hashing, BCrypt adds random string ("salt") to password:	
```java
"fluffy123" + "x7kq29" (random salt) → hash it → "$2a$10$x7kq29..."
```
Same password -> different hashes b/c salt is different

2. Cost factor - BCrypt is intentionally slow. The `10` in `$2a$10$...` means it runs the hash 2^10 = 1024 times. This makes brute force attacks take way longer.

## *My Code example* 
In `UserProfileService.create()`:
```java
userProfile.setPassword(passwordEncoder.encode(userProfile.getPassword()));
return userProfileRepository.save(userProfile);
```

`passwordEncoder.encode()` does all of the above — adds a random salt, runs it through BCrypt with cost factor 10, and returns something like:

```
$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lh9i
```
which gets saved in the DB (original password is gone)

---
At Login, in `AuthService.login()`:
```java
if (!passwordEncoder.matches(request.password(), user.getPassword())) {
    throw new ResponseStatusException(HttpStatus.UNAUTHORIZED, "Invalid credentials");
}
```

`passwordEncoder.matches()` takes the plain password the user just typed, extracts the salt from the stored hash, re-hashes the input the same way, and compares. It never "decrypts" — it just re-hashes and checks if they match.


- User registers with `"fluffy123"`
- BCrypt hashes it → `"$2a$10$xyz..."` → saved to DB
- `"fluffy123"` is gone forever
- User logs in with `"fluffy123"`
- BCrypt hashes it again with the same salt → `"$2a$10$xyz..."`
- The two hashes match → user is authenticated


## Dependency / Setup
### pom.xml
in `pom.xml`
```xml
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-crypto</artifactId>
</dependency>
```
Gives BCrypt


### Bean in `SecurityConfig.java`
```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}
```
What is a bean? (see [[@Bean and @Configuration]])
`@Bean` -> Spring create one instance of this object and manage it for me
whenever I say I need `PasswordEncoder`, hand me the same instance

---
Injecting where I need it 
In `UserProfileService` and `AuthService`, you declare it as a constructor parameter:

```java
private final PasswordEncoder passwordEncoder;

public AuthService(PasswordEncoder passwordEncoder, ...) {
    this.passwordEncoder = passwordEncoder;
}
```

Spring sees `PasswordEncoder` in the constructor, looks up its beans, finds the `BCryptPasswordEncoder` you defined, and injects it automatically. This is called **dependency injection** (see [[Dependency Injection]]).

---

**So the full chain is:**
```
pom.xml adds the library
    ↓
@Bean in SecurityConfig creates a BCryptPasswordEncoder instance
    ↓
Spring injects it into any class that asks for PasswordEncoder
    ↓
You call .encode() and .matches() on it
```

## To add
- `spring-security-crypto` is already included by `spring-boot-starter-security`, so it isn't needed twice

---
**Prev:** [[HTTP Headers & Methods]] · **Up:** [[Security Overview]] · **Next:** [[Spring Security Pipeline]]
**Related:** [[Dependency Injection]] · [[@Bean and @Configuration]] · [[SecurityConfig]] · [[Auth flow]]
