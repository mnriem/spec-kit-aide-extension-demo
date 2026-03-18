# Work Item 003: React 19 Frontend Scaffold

> **Queue:** queue-001 | **Stage:** 1 — Project Foundation & Authentication
> **Status:** ✅ Complete
> **Created:** 2026-03-18

---

## Description

Bootstrap a React 19 application in a `frontend/` directory using Material UI (MUI) 6 as the component library. Integrate the frontend build into the Maven lifecycle using `frontend-maven-plugin` so that `npm install` and `npm run build` run automatically during `mvn package`. The production build output must be copied into Spring Boot's `src/main/resources/static/` directory (or equivalent classpath location) so that the React app is served directly by the Spring Boot application at `http://localhost:8080`.

After this item, the React app should display a minimal landing page when accessing the root URL, served entirely by the Spring Boot backend with no separate dev server required in production.

---

## Acceptance Criteria

- [ ] A `frontend/` directory exists at the project root containing a React 19 application
- [ ] `package.json` declares React 19 and MUI 6 (`@mui/material`, `@mui/icons-material`, `@emotion/react`, `@emotion/styled`) as dependencies
- [ ] The React app can be started independently via `cd frontend && npm start` for local development
- [ ] `frontend-maven-plugin` is configured in `pom.xml` to:
  - Install Node.js (LTS version) and npm locally within the project
  - Run `npm install` during the `generate-resources` phase
  - Run `npm run build` during the `generate-resources` phase
- [ ] The React production build output is copied to `src/main/resources/static/` (or `target/classes/static/`) so Spring Boot serves it
- [ ] Running `mvn clean package -DskipTests` builds both the backend and frontend without errors
- [ ] Accessing `http://localhost:8080` in a browser (after `mvn spring-boot:run`) displays the React app instead of Spring Security's default login page
- [ ] Spring Security is configured to permit unauthenticated access to static frontend resources (`/`, `/index.html`, `/static/**`, `/*.js`, `/*.css`, etc.)
- [ ] The React app renders a minimal MUI-styled page (e.g., an AppBar with "FamilyTrade" title)

---

## Implementation Steps

### 1. Create the React App

In the project root, use `npx create-react-app frontend` (or Vite — see Decisions) to bootstrap a React 19 project. After creation:

- Update `package.json` to ensure React 19 is used
- Install MUI 6 dependencies: `@mui/material`, `@mui/icons-material`, `@emotion/react`, `@emotion/styled`
- Install Roboto font and MUI icons if desired

### 2. Create a Minimal Landing Page

Replace the default `App.js`/`App.tsx` with a minimal MUI page:

- An `AppBar` with the title "FamilyTrade"
- A `Typography` body element with a placeholder message (e.g., "Welcome to FamilyTrade")
- Apply MUI's `CssBaseline` for consistent styling

### 3. Configure Build Output Path

Configure the React build tool to output production files to a location that the Maven plugin can copy into Spring Boot's static resources:

- If using Create React App: set `"homepage": "."` in `package.json` so asset paths are relative
- If using Vite: configure `base: "./"` in `vite.config.js` and set `build.outDir` appropriately

### 4. Add `frontend-maven-plugin` to `pom.xml`

Add the `com.github.eirslett:frontend-maven-plugin` plugin to the `<build><plugins>` section:

```xml
<plugin>
    <groupId>com.github.eirslett</groupId>
    <artifactId>frontend-maven-plugin</artifactId>
    <version>1.15.1</version>
    <configuration>
        <workingDirectory>frontend</workingDirectory>
        <nodeVersion>v22.14.0</nodeVersion>
    </configuration>
    <executions>
        <execution>
            <id>install-node-and-npm</id>
            <goals><goal>install-node-and-npm</goal></goals>
        </execution>
        <execution>
            <id>npm-install</id>
            <goals><goal>npm</goal></goals>
            <configuration>
                <arguments>install</arguments>
            </configuration>
        </execution>
        <execution>
            <id>npm-build</id>
            <goals><goal>npm</goal></goals>
            <phase>generate-resources</phase>
            <configuration>
                <arguments>run build</arguments>
            </configuration>
        </execution>
    </executions>
</plugin>
```

### 5. Copy Build Output to Static Resources

Add the `maven-resources-plugin` (or equivalent) to copy the React build output into `target/classes/static/`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <executions>
        <execution>
            <id>copy-frontend-build</id>
            <phase>generate-resources</phase>
            <goals><goal>copy-resources</goal></goals>
            <configuration>
                <outputDirectory>${project.build.directory}/classes/static</outputDirectory>
                <resources>
                    <resource>
                        <directory>frontend/build</directory>
                    </resource>
                </resources>
            </configuration>
        </execution>
    </executions>
</plugin>
```

Adjust `frontend/build` to `frontend/dist` if using Vite.

### 6. Update Spring Security Configuration

Modify `SecurityConfig.java` to permit unauthenticated access to frontend static resources:

```java
http.authorizeHttpRequests(auth -> auth
    .requestMatchers("/", "/index.html", "/static/**", "/*.js", "/*.css", "/*.ico", "/*.json").permitAll()
    .requestMatchers("/api/**").authenticated()
    .anyRequest().permitAll()
);
```

Disable CSRF for API endpoints (will be revisited when JWT is implemented in Item 005).

### 7. Update Dockerfile

Update the `Dockerfile` build stage to also handle the frontend build. Since `frontend-maven-plugin` handles this during `mvn package`, ensure the `frontend/` directory is copied into the Docker build context:

```dockerfile
COPY frontend ./frontend
```

This line should be added before `RUN mvn clean package` in the build stage.

---

## Dependencies

- **Item 001** (Spring Boot project scaffold) — ✅ Complete. The Maven project, `pom.xml`, and `SecurityConfig.java` are in place.
- **Item 002** (Docker Compose setup) — ✅ Complete. The Dockerfile and `docker-compose.yml` exist and will need minor updates.

---

## Decisions & Trade-offs

- **Vite over Create React App (CRA):** CRA is deprecated and unmaintained. Vite was chosen for its fast build times, active maintenance, and modern ESM-based architecture. The spec's implementation steps were adapted accordingly (`frontend/dist` instead of `frontend/build`, `vite.config.js` instead of CRA config).
- **Manual project creation over scaffolding CLI:** Files were created manually rather than using `create-vite` to have full control over the structure and avoid unnecessary boilerplate (e.g., default CSS, logos, test setup).
- **Vite dev server proxy:** Configured the Vite dev server to proxy `/api` and `/actuator` requests to `localhost:8080`, enabling frontend-only development with `npm start` while the Spring Boot backend runs separately.
- **CSRF disabled for `/api/**`:** CSRF protection is disabled for API endpoints since they will use JWT (stateless) authentication in Item 005. This is noted as intentional and will be revisited.
- **Form login disabled:** Spring Security's default form login was disabled since the React app will provide its own login UI (Item 007). This ensures `/` serves the React app instead of a Spring Security login page.
- **Roboto font bundled:** `@fontsource/roboto` is included as an npm dependency for MUI's recommended font, avoiding CDN dependencies.

---

## Verification

- `mvn clean package -DskipTests` completes without errors (both backend and frontend build)
- `mvn spring-boot:run` starts the app and `http://localhost:8080` displays the React landing page
- The browser shows an MUI-styled page with "FamilyTrade" in the AppBar

---

## Completion Reminder

When this item is complete, update [docs/aide/progress.md](../progress.md):
- Row 1.3 (React 19 frontend scaffold): 📋 → ✅
