By default, Spring Boot will load properties from: `application.properties`
This is created by Spring Initializr
![[Pasted image 20261214164051.png]]

By Default, Spring Boot reads information from a standard properties file (`src/main/resources/application.properties`)

Can define ANY custom properties 
and your springboot app can access properties using @Value annotation through springboot injection

e.g.
![[Pasted image 20261214164255.png]]