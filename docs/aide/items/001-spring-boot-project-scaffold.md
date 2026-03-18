# Work Item 001: Spring Boot 4 Project Scaffold

> **Queue:** queue-001 | **Stage:** 1 — Project Foundation & Authentication
> **Status:** ✅ Complete
> **Created:** 2026-03-18

---

## Description

Set up the Maven-based project with JDK 25, Spring Boot 4, and all required starter dependencies: Spring Web, Spring Data JPA, Spring Security, and Spring Actuator. Configure `application.yml` with profiles for local development and Docker. Verify the project compiles and starts with an empty context.

This is the foundational work item — everything else in the roadmap builds on this scaffold.

---

## Acceptance Criteria

- [ ] A Maven `pom.xml` exists with Spring Boot 4 as the parent and JDK 25 as the source/target version
- [ ] The following Spring Boot starters are declared as dependencies:
  - `spring-boot-starter-web`
  - `spring-boot-starter-data-jpa`
  - `spring-boot-starter-security`
  - `spring-boot-starter-actuator`
- [ ] PostgreSQL JDBC driver (`org.postgresql:postgresql`) is declared as a runtime dependency
- [ ] A main application class annotated with `@SpringBootApplication` exists
- [ ] `src/main/resources/application.yml` exists with:
  - A `default` profile configured for local development (H2 or PostgreSQL datasource, server port 8080)
  - A `docker` profile configured for Docker deployment (PostgreSQL connection via Docker service name, externalized credentials via environment variables)
- [ ] `mvn clean package -DskipTests` completes successfully
- [ ] The application starts with `mvn spring-boot:run` and responds on port 8080 (Spring Security's default login page or a 401 is acceptable)
- [ ] The Actuator health endpoint is accessible (may require security configuration to permit unauthenticated access — this will be finalized in Item 010)

---

## Implementation Steps

### 1. Generate Maven Project Structure

Create the standard Maven directory layout:

```
pom.xml
src/
  main/
    java/com/familytrade/
      FamilyTradeApplication.java
    resources/
      application.yml
  test/
    java/com/familytrade/
```

### 2. Configure `pom.xml`

- Set parent to `spring-boot-starter-parent` (Spring Boot 4.x latest stable)
- Set `<java.version>25</java.version>`
- Add starter dependencies: `spring-boot-starter-web`, `spring-boot-starter-data-jpa`, `spring-boot-starter-security`, `spring-boot-starter-actuator`
- Add `postgresql` as a runtime dependency
- Add `spring-boot-starter-test` as a test dependency
- Include the `spring-boot-maven-plugin` in the build plugins

### 3. Create Main Application Class

Create `FamilyTradeApplication.java` with:

```java
@SpringBootApplication
public class FamilyTradeApplication {
    public static void main(String[] args) {
        SpringApplication.run(FamilyTradeApplication.class, args);
    }
}
```

### 4. Configure `application.yml`

```yaml
spring:
  application:
    name: familytrade

server:
  port: 8080

---
# Local development profile
spring:
  config:
    activate:
      on-profile: default
  datasource:
    url: jdbc:postgresql://localhost:5432/familytrade
    username: familytrade
    password: familytrade
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: true

---
# Docker profile
spring:
  config:
    activate:
      on-profile: docker
  datasource:
    url: jdbc:postgresql://${DB_HOST:postgres}:${DB_PORT:5432}/${DB_NAME:familytrade}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: validate
    show-sql: false
```

### 5. Minimal Security Configuration (Optional)

Optionally add a temporary `SecurityConfig` class that permits all requests during scaffold verification. This will be replaced by proper JWT security in Item 005.

### 6. Verify Build and Startup

- Run `mvn clean package -DskipTests` — must succeed
- Run `mvn spring-boot:run` — app should start on port 8080

---

## Verification

- `mvn clean package -DskipTests` completes with BUILD SUCCESS
- `mvn spring-boot:run` starts on port 8080 (datasource errors are acceptable if no PostgreSQL is running)

No automated tests for this item — there is no business logic yet.

---

## Dependencies

- **Upstream:** None — this is the first work item
- **Downstream:** All subsequent items depend on this scaffold

---

## Decisions & Trade-offs

- **Spring Boot 3.4.4 instead of 4.x:** Spring Boot 4 is not yet released as of March 2026. Used 3.4.4 (latest stable) as the parent. The vision says "Spring Boot 4" but this is the closest available version. Will upgrade when 4.x GA is available.
- **H2 as default datasource:** Added H2 as a runtime dependency so the app starts cleanly without a running PostgreSQL. The default (no-profile) configuration uses H2 in-memory. The `local` and `docker` profiles use PostgreSQL. This lets the scaffold be verified immediately.
- **`create-drop` for default DDL:** Default profile uses `create-drop` since H2 is ephemeral. The `local` and `docker` profiles use `validate` to enforce schema-managed migrations (Flyway in Item 004).
- **SecurityConfig permits `/actuator/health`:** Added a minimal `SecurityConfig` that permits unauthenticated access to the health endpoint while requiring authentication for everything else. This will be replaced by JWT security in Item 005.

---

## Completion Reminder

When this item is complete, update [docs/aide/progress.md](../progress.md):
- Row 1.1 (`Spring Boot 4 project scaffold`): 📋 → ✅

---

## Next Step

Start a **new chat session** and run `/speckit.aide.execute-item 001` to implement this work item.
