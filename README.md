# Thymeleaf User Management

Academic lab: server-rendered user management with Spring Boot, Thymeleaf and JPA.

## What this project demonstrates

UserController renders HTML templates backed by UserRepository and the User entity. Configure the local MySQL database named thymeleaf before startup.

## Technology

- Java 17 and Maven
- `spring-boot-starter-data-jpa`
- `spring-boot-starter-data-rest`
- `spring-boot-starter-thymeleaf`
- `spring-boot-starter-web`
- `spring-boot-devtools`
- `mysql-connector-j`
- `spring-boot-starter-validation`
- `spring-boot-starter-test`

## Repository layout

| Path | Purpose |
| --- | --- |
| [demothymeleaf/pom.xml](demothymeleaf/pom.xml) | Build and dependency definitions |
| [demothymeleaf/src/main/java/](demothymeleaf/src/main/java/) | Application source |
| [demothymeleaf/src/main/resources/application.properties](demothymeleaf/src/main/resources/application.properties) | Runtime configuration |

## Local setup

Install a compatible JDK and Maven. Start any database or identity provider described above, then configure the connection locally. Spring Boot datasource values can be overridden with SPRING_DATASOURCE_URL, SPRING_DATASOURCE_USERNAME and SPRING_DATASOURCE_PASSWORD.

Commands below start at the repository root:

```bash
cd demothymeleaf
mvn clean package -DskipTests
mvn spring-boot:run
```

## Verification

Run `mvn test` from `demothymeleaf`. This invokes the existing Maven test lifecycle; it does not imply that an automated test suite exists. Database-backed integration tests require their configured services. For Spring Boot modules, open http://localhost:8080 after startup and exercise the routes described above.

## Configuration and security

This is an academic learning project. Demonstration accounts, permissive local settings and sample secrets are unsuitable for public deployment. Keep credentials in environment variables or untracked local configuration, and review the dependency versions before deployment. Existing generated files remain tracked until a separate cleanup is approved.
