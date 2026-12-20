---
type: code
---
By default, Spring Boot will load properties from: `src/main/resources/application.properties`
This is created by Spring Initializr
![[Pasted image 20261214164051.png]]

Can define ANY custom properties 
and your springboot app can access properties using @Value annotation through springboot injection

e.g.
![[Pasted image 20261214164255.png]]

## To add
- Default values: `@Value("${prop:default}")` (used in [[JwtService & JwtAuthenticationFilter]])
- `@ConfigurationProperties` for groups of related properties
- `application.yml` as an alternative format
- Profiles (`application-dev.properties`, `spring.profiles.active`)
- Overriding properties with environment variables (used by `jwt.secret=${JWT_SECRET}`)

---
**Prev:** [[REST Controller]] · **Up:** [[SpringBoot Overview]] · **Next:** [[IoC & the Spring Container]]
**Related:** [[pom.xml]] · [[JwtService & JwtAuthenticationFilter]]
