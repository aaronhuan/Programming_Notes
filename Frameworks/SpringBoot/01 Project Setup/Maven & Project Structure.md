---
type: theory
---
![[Pasted image 20261213232622.png]]
Maven = Project Management tool



![[Pasted image 20261213232830.png]]

Resources > Static 
is where you put the static items such as HTML files, CSS, JavaScript, images

![[Pasted image 20261214165102.png]]


Maven Wrapper Files
mvnw allows you to run a Maven project
- no need to have Maven installed/present on your path
- if the wrong version of Maven is on computer -> auto downloads correct version and runs Maven

![[Pasted image 20261214161557.png]]
![[Pasted image 20261214161609.png]]
*Note: on Linux/Mac the file is just `mvnw` (no `.sh`), see the folder screenshot above.*

If you already have Maven installed previously -> you can ignore the mvnw files (but keep them in the project: they pin the Maven version for teammates and CI)
just use Maven as you normally would e.g. `mvn clean compile test`


---
**Prev:** [[Why Spring Boot]] · **Up:** [[SpringBoot Overview]] · **Next:** [[pom.xml]]
**Related:** [[Why Spring Boot]] · [[pom.xml]]
