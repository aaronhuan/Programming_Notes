---
type: theory
---
### Head
`Head` is like `GET` but the server only returns the **headers**, no body. 
Same response as `GET` but empty:
```
GET  /api/user/123  →  headers + body (the user JSON)
HEAD /api/user/123  →  headers only, no body
```
used for checking something exists/get metadata without downloading full response. 

---
### Content-Type
A header that describes what format the body of the request or response is in. 
Goes both ways:
- Request `Content-Type`- "I'm sending you JSON in the body"
- Response `Content-Type`- "I'm sending you JSON back"

```
Content-Type: application/json        ← JSON body
Content-Type: application/xml         ← XML body
Content-Type: multipart/form-data     ← file upload
Content-Type: application/x-www-form-urlencoded  ← HTML form submit
```
the last two (`multipart/form-data` and `x-www-form-urlencoded`), plus `text/plain`, are considered "standard" (CORS-safelisted) by browsers- what old HTML forms have always sent.
anything else (including `application/json`) will trigger a preflight.

** *note* Spring Boot's `spring-boot-starter-webmvc` has `Jackson` which automatically converts Java objects to JSON and sets `Content-Type: application/json` on responses

---
### `X-` headers
A convention.
`X-` prefix means "this is non-standard, made up by whoever build this":
```
X-API-KEY: abc123          ← custom API key header
X-Request-ID: xyz789       ← custom request tracking
X-Custom-Header: whatever  ← anything you make up
```
any non-safelisted header triggers preflight, whether it starts with `X-` or not (e.g. `Authorization`). The `X-` prefix is an old convention and is officially discouraged (RFC 6648).


---
**Prev:** [[Lazy Initialization]] · **Up:** [[Security Overview]] · **Next:** [[Passwords & Hashing]]
**Related:** [[CORS]]
