---
type: code
---
## What it is
- What does a `@Configuration` class with a `SecurityFilterChain` `@Bean` do?
- Which chain does it configure? See [[Spring Security Pipeline]]

## The `SecurityFilterChain` bean
- Method signature: `@Bean public SecurityFilterChain securityFilterChain(HttpSecurity http)`
- What does `http.build()` return?

## CSRF
- What is CSRF, and why is it usually disabled (`http.csrf(...)`) for a stateless JWT API?

## Session management
- What does `sessionManagement(...)` with `SessionCreationPolicy.STATELESS` change, and why does a JWT API want it?

## Authorization rules
- `authorizeHttpRequests(...)`: which paths use `permitAll()` (e.g. `/auth/**`) and which need `authenticated()`?
- Does the order of the rules matter?

## Registering the JWT filter
- `addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)`: why *before* that filter?
- Where does the `JwtAuthenticationFilter` instance come from (it is not a `@Component`)?

## CORS
- `.cors(cors -> cors.configurationSource(corsConfigurationSource()))`: see [[CORS]]

## PasswordEncoder bean
- `@Bean PasswordEncoder passwordEncoder()` returning `BCryptPasswordEncoder`: see [[Passwords & Hashing]]

## *My Code example*
- Paste your `SecurityConfig.java` here and annotate each part.

---
**Prev:** [[Spring Security Pipeline]] · **Up:** [[Security Overview]] · **Next:** [[CORS]]
**Related:** [[@Bean and @Configuration]] · [[Passwords & Hashing]] · [[Spring Security Pipeline]] · [[CORS]] · [[JwtService & JwtAuthenticationFilter]] · [[Auth flow]]
