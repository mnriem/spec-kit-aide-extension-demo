# Work Item 002: Docker Compose Setup

> **Queue:** queue-001 | **Stage:** 1 — Project Foundation & Authentication
> **Status:** ✅ Complete
> **Created:** 2026-03-18

---

## Description

Create a complete Docker Compose environment for the FamilyTrade application. This includes a `docker-compose.yml` orchestrating the Spring Boot app and a PostgreSQL 17 database, a `Dockerfile` to build the app image, and a `.env` file for externalizing secrets and configuration. Once complete, `docker compose up` should build and start both services with the app connecting to PostgreSQL.

---

## Acceptance Criteria

- [ ] A `Dockerfile` exists in the project root that builds the Spring Boot app into a runnable container image
- [ ] A `docker-compose.yml` exists with two services: `app` (Spring Boot) and `postgres` (PostgreSQL 17)
- [ ] The `postgres` service uses a named Docker volume for data persistence
- [ ] A `.env` file exists with environment variables for: database credentials (`DB_USERNAME`, `DB_PASSWORD`, `DB_NAME`), database host/port (`DB_HOST`, `DB_PORT`), and any other externalized config (e.g., `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `JWT_SECRET`)
- [ ] `.env` is added to `.gitignore` (a `.env.example` with placeholder values is committed instead)
- [ ] The Spring Boot app starts with the `docker` profile active when running inside the container
- [ ] The app service depends on the postgres service being healthy before starting
- [ ] `docker compose up --build` starts both services and they can communicate
- [ ] The app is accessible at `http://localhost:8080` from the host machine

---

## Implementation Steps

### 1. Create `.env` and `.env.example`

Create `.env` with default development values:

```
DB_HOST=postgres
DB_PORT=5432
DB_NAME=familytrade
DB_USERNAME=familytrade
DB_PASSWORD=familytrade
ADMIN_USERNAME=admin
ADMIN_PASSWORD=admin
JWT_SECRET=changeme
```

Create `.env.example` with the same keys but placeholder values. Add `.env` to `.gitignore`.

### 2. Create `Dockerfile`

Multi-stage Dockerfile:
- **Build stage:** Use a Maven + JDK 25 base image, copy `pom.xml` and `src/`, run `mvn clean package -DskipTests` to produce the fat JAR.
- **Runtime stage:** Use a minimal JDK 25 runtime image, copy the JAR from the build stage, expose port 8080, set `SPRING_PROFILES_ACTIVE=docker` as the default profile, and define the entrypoint as `java -jar`.

### 3. Create `docker-compose.yml`

Define two services:

**`postgres` service:**
- Image: `postgres:17`
- Environment variables from `.env` (`POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` mapped from `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`)
- Named volume `pgdata` mounted to `/var/lib/postgresql/data`
- Healthcheck using `pg_isready`
- Expose port 5432 to the host (for local development tools)

**`app` service:**
- Build from the project root `Dockerfile`
- Environment variables from `.env` (pass through `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`, `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `JWT_SECRET`)
- `SPRING_PROFILES_ACTIVE=docker`
- Port mapping `8080:8080`
- `depends_on` postgres with `condition: service_healthy`

### 4. Update `.gitignore`

Add `.env` entry if not already present.

### 5. Update `application.yml` docker profile (if needed)

The existing `docker` profile in `application.yml` already references `${DB_HOST}`, `${DB_PORT}`, `${DB_NAME}`, `${DB_USERNAME}`, and `${DB_PASSWORD}` — no changes needed unless additional properties are required.

---

## Dependencies

- **Item 001** (Spring Boot project scaffold) — ✅ Complete. The Maven project, `pom.xml`, application class, `application.yml` with `docker` profile, and `SecurityConfig` are all in place.

---

## Decisions & Trade-offs

- **JDK 25 Docker images:** Used `maven:3.9-eclipse-temurin-25` for build and `eclipse-temurin:25-jre` for runtime. Both are available on Docker Hub and match the project's JDK 25 target.
- **Removed explicit H2 driver-class-name:** The default `application.yml` profile had `driver-class-name: org.h2.Driver` which wasn't overridden by the docker profile, causing a conflict. Removed it so Spring Boot auto-detects the driver from the JDBC URL in all profiles.
- **JPA ddl-auto in docker profile:** Set to `update` so Hibernate can create tables when no migration tool (Flyway/Liquibase) is configured yet. This will be revisited when Item 004 adds database migrations.
- **Multi-stage Dockerfile:** Build stage pulls Maven dependencies first (cached layer), then copies source — this optimizes rebuild times when only code changes.
- **No .dockerignore yet:** Not added since the build context is small. Can be added later if needed.

---

## Verification

- `docker compose up --build` completes without errors
- `curl http://localhost:8080/actuator/health` returns a response (200 or 401 is acceptable at this stage)
- PostgreSQL data persists across `docker compose down` / `docker compose up` cycles (volume survives)

---

## Completion Reminder

When this item is complete, update `docs/aide/progress.md`: change item 1.2 from 📋 to ✅.
