# Queue 001: Project Foundation & Authentication

> **Source:** Stage 1 of the roadmap
> **Created:** 2026-03-18
> **Scope:** Establish the full technology stack, build infrastructure, and implement secure multi-user authentication.

---

### Item 001: Spring Boot 4 Project Scaffold

Set up the Maven-based project with JDK 25, Spring Boot 4, and all required starter dependencies: Spring Web, Spring Data JPA, Spring Security, and Spring Actuator. Configure `application.yml` with profiles for local development and Docker. Verify the project compiles and starts with an empty context.

### Item 002: Docker Compose Setup

Create `docker-compose.yml` with a Spring Boot app service and PostgreSQL 17 service. Configure a Docker volume for PostgreSQL data persistence, an `.env` file for environment-based configuration (database credentials, admin account settings, JWT secret), and a Dockerfile for the Spring Boot app. Verify `docker compose up` starts both services and they can communicate.

### Item 003: React 19 Frontend Scaffold

Bootstrap a React 19 app in a `frontend/` directory with Material UI (MUI) 6. Configure `frontend-maven-plugin` in the Maven build to run `npm install` and `npm run build`, with output copied to Spring Boot's static resources directory. Verify the React app is served at `http://localhost:8080` when the Spring Boot app runs.

### Item 004: User Database Schema & Seed Data

Create the `users` table with columns: `id`, `username`, `email`, `password_hash`, `role` (ADMIN/MEMBER), `failed_login_attempts`, `locked_until`, `created_at`, `updated_at`. Implement a database migration (Flyway or Liquibase). Add a startup initializer that seeds a default admin account with credentials configurable via environment variables. Verify the schema is created on startup and the admin record exists.

### Item 005: JWT Authentication Backend

Implement JWT token generation (login) and validation (request filter). Create the `POST /api/auth/login` endpoint that accepts username/password and returns a signed JWT containing user ID, username, and role. Add a Spring Security filter that extracts and validates the JWT on all `/api/**` requests. Configure stateless session management. Verify login returns a valid token and secured endpoints reject unauthenticated requests.

### Item 006: Login UI

Build a React login page with a username/password form using MUI components. On successful login, store the JWT in memory (not localStorage) and redirect to the dashboard shell. Display user-friendly error messages for invalid credentials and locked accounts. Verify end-to-end login flow from the browser through the API.

### Item 007: User Management API

Implement admin-only REST endpoints: `POST /api/users` to create a member account, `GET /api/users` to list all users, and `PUT /api/users/{id}/status` to activate/deactivate an account. Secure all endpoints so only users with the ADMIN role can access them. Validate input (unique username/email, password strength). Verify a member receives 403 when calling these endpoints.

### Item 008: User Management UI

Build an admin-only UI page listing all member accounts in a table (username, email, role, status, created date). Include a "Create Member" form/dialog with fields for username, email, password, and role. Add activate/deactivate toggles per user row. Verify the page is accessible only when logged in as admin.

### Item 009: Role-Based Access Control

Implement Spring Security method-level authorization (`@PreAuthorize`) on all controllers. Ensure ADMIN role has full access to all endpoints. Ensure MEMBER role is restricted to their own data — accessing another user's resources returns 403. Add a security configuration class that defines the authorization rules. Verify with integration tests that role restrictions are enforced.

### Item 010: Account Lockout, Health Check & Navigation Shell

Implement account lockout: after 5 consecutive failed login attempts, lock the account for 15 minutes; return an appropriate error message to the UI. Expose the Spring Boot Actuator `/actuator/health` endpoint for Docker container health monitoring. Build the React navigation shell with a top navigation bar containing links for Dashboard, Portfolios, Trades, Watchlist, and Profile — each with a placeholder page component. Verify lockout behavior, health endpoint response, and navigation routing.
