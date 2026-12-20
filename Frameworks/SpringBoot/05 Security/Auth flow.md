---
type: mixed
---
## Overview
- signup → hash → login → matches → generateToken → client stores token → `Authorization: Bearer` → filter → SecurityContext → controller
- Summarize the whole flow in a few sentences (fill in last).

## 1. Signup
- Which endpoint and controller receive the signup request?
- What does the request body contain?

## 2. Hash
- Where is the password hashed (`UserProfileService.create()`), and with what? See [[Passwords & Hashing]]
- What gets saved to the database?

## 3. Login
- Which endpoint receives the login request, and what is in the body?
- How is the user looked up?

## 4. `matches`
- How does `passwordEncoder.matches()` check the password?
- What happens on a mismatch (status code, message)?

## 5. `generateToken`
- What goes into the token (`sub`, `iat`, `exp`)? See [[JwtService & JwtAuthenticationFilter#Service]]
- What does the login response send back to the client?

## 6. Client stores token
- Where does the client keep the token (e.g. `expo-secure-store`), and why there?

## 7. `Authorization: Bearer`
- How is the token attached to every later request? See [[JWT (JSON Web Token)#Usage of JWT]]

## 8. Filter
- What does `JwtAuthenticationFilter` check?
- What happens if the token is missing, invalid or expired? See [[Spring Security Pipeline]]

## 9. SecurityContext
- What is stored in the `SecurityContextHolder`, and for how long?

## 10. Controller
- How does a controller read the current user?
- Which rule in [[SecurityConfig]] decides whether the request is allowed?

---
**Prev:** [[JwtService & JwtAuthenticationFilter]] · **Up:** [[Security Overview]]
**Related:** [[Passwords & Hashing]] · [[Spring Security Pipeline]] · [[SecurityConfig]] · [[JWT (JSON Web Token)]]
