# 👥 User Management API

A REST API for managing user accounts — admin CRUD, self-service profile, password change, role-based access, and soft deletion — built with Spring Core, Spring MVC, and Spring Data JPA **without Spring Boot**: every piece of configuration (DataSource, EntityManagerFactory, DispatcherServlet, transaction manager) is declared manually in Java config, the way Boot's auto-configuration would otherwise hide it.

---

## 📋 Table of Contents

-   [Overview](#overview)
-   [Key Features](#key-features)
-   [Technologies Used](#technologies-used)
-   [Project Structure](#project-structure)
-   [Architecture & Data Model](#architecture)
-   [Getting Started (How to Run)](#getting-started)
-   [Verification](#verification)
-   [API Endpoints](#api-endpoints)
-   [Testing & CI](#testing)
-   [Troubleshooting & Pitfalls](#troubleshooting)
-   [Known Limitations](#limitations)
-   [Performance Criteria](#performance-criteria)
-   [Implemented User Stories](#implemented-user-stories)
-   [Author](#author)
-   [License](#license)

---

## <div id="overview">🎯 Overview</div>

User Management API exposes a single resource — users — with two access levels. An `ADMIN` can create, list, inspect, update, and deactivate any account; a regular `USER` can only see and edit their own profile and change their own password. The project doubles as a study of how Spring works under the hood: no Boot, no `web.xml`, no auto-configuration.

**Main objectives:**

-   Configure Spring by hand: root context (services, JPA, security) and web context (controllers, interceptors) wired explicitly.
-   Enforce authentication on every `/api/**` route and authorization (admin vs. self) in the service layer.
-   Never expose passwords: BCrypt-hashed at rest, absent from every response DTO.
-   Return one consistent JSON error format for every failure, from validation to unknown endpoints.
-   Keep deleted accounts traceable through soft deletion (`active = false`) instead of physical removal.

---

## <div id="key-features">🛠 Key Features</div>

**1. Authentication & Authorization**

-   HTTP Basic authentication on all `/api/**` endpoints, enforced by a custom `AuthInterceptor` (no Spring Security filter chain).
-   Credentials are checked against the database on every request; deactivated accounts cannot log in.
-   Two roles, `ADMIN` and `USER`: admin-only endpoints return `403` for regular users, missing or wrong credentials return `401` with a `WWW-Authenticate` challenge header.
-   Passwords are stored only as BCrypt hashes (`spring-security-crypto`).

**2. Admin User Management**

-   Create users with name, email, password, and role (`201 Created`).
-   List active users sorted by id, optionally paginated with `size` / `page` query parameters (`size` capped at 100; invalid pagination → `400`).
-   Get, update (name/email), and deactivate any user by id.
-   Deactivation is a soft delete: the row stays in the database, the user disappears from lists and lookups (`404`) and can no longer authenticate. An admin cannot deactivate their own account or the last active admin (`409`).

**3. Self-Service (`/me`)**

-   View your own profile.
-   Update your own name and email.
-   Change your password by providing the current one (wrong current password → `400`).

**4. Validation & Error Handling**

-   Bean Validation on request DTOs: non-blank name, valid email format, password of 8–72 characters, required role.
-   Unique email enforced twice: checked in the service for a clean `409 Conflict`, and guaranteed by a unique column constraint — if two concurrent creates race past the check, the constraint violation is also mapped to `409`, never `500`. Emails are trimmed and lowercased on create/update and at login, so ` User@Example.COM ` and `user@example.com` are the same account.
-   A central `@RestControllerAdvice` maps every failure to the same error body (`timestamp`, `status`, `error`, `message`, `path`, plus `fieldErrors` for validation): `400` validation / malformed JSON / wrong parameter type / wrong current password, `401`, `403`, `404` user or endpoint, `405`, `409`, `415`, and a logged `500` fallback.

**5. Persistence & Auditing**

-   JPA entity `User` (table `users`) with generated id, unique email, role stored as a string enum, and `active` flag.
-   `createdAt` / `updatedAt` timestamps maintained automatically via `@PrePersist` / `@PreUpdate`.
-   Transactional service layer (`@Transactional`, read-only for queries); derived repository queries such as `findByEmailAndActiveTrue`.
-   Demo accounts (one admin, two users, one deactivated user) seeded on first startup when the table is empty.

**6. Testing & API Collection**

-   29 automated tests: Mockito unit tests and MockMvc integration tests covering auth, roles, pagination, validation, conflicts, and soft deletion — self-contained from a fresh clone (test-scoped H2 config, no `db.properties` needed) and run in GitHub Actions CI on every push and pull request.
-   A Postman collection under `postman/` with admin, self-service, and error-case requests.

---

## <div id="technologies-used">💻 Technologies Used</div>

-   **Java 17**: Language level set in the Maven compiler plugin (records for request DTOs)
-   **Spring Framework 7.0.9** (Core + WebMVC): Manual Java config, `DispatcherServlet` registered via `WebApplicationInitializer` — no Spring Boot, no `web.xml`
-   **Spring Data JPA 4.1.1 + Hibernate 7.4.13.Final**: Repository generation, ORM, transactions
-   **HikariCP 7.1.0**: Connection pooling
-   **H2 2.5.252**: Database used by the example configuration (in-memory)
-   **Jackson 2.22.3** (+ JSR-310 module): JSON serialization, including `Instant` timestamps
-   **Hibernate Validator 9.1.5.Final**: Bean Validation on DTOs
-   **Spring Security Crypto 7.1.1**: BCrypt password hashing only — authentication itself is a custom interceptor
-   **Logback 1.6.3**: Logging
-   **Maven 3.9+** (compiler / war / surefire plugins declared in `pom.xml`): Build, packaging as a WAR (`user-management.war`)
-   **JUnit Jupiter 5.14.4 + Mockito 5.24.0 + Spring Test (MockMvc)**: Unit and integration tests
-   **Postman**: Ready-made request collection

---

## <div id="project-structure">📁 Project Structure</div>

```
User-Management-API/
├── .github/workflows/ci.yml       # CI: JDK 21, mvn -B verify on push / pull request
├── pom.xml
├── postman/                       # Postman collection (admin / me / errors) + globals
└── src/
    ├── main/
    │   ├── java/org/spring/
    │   │   ├── config/
    │   │   │   ├── RootConfig.java           # Root context: services + seeder
    │   │   │   ├── WebConfig.java            # @EnableWebMvc, controllers, auth interceptor
    │   │   │   ├── JpaConfig.java            # DataSource, EntityManagerFactory, transactions
    │   │   │   ├── SecurityConfig.java       # BCrypt PasswordEncoder bean
    │   │   │   └── SpringMvcInitializer.java # Registers DispatcherServlet (replaces web.xml)
    │   │   ├── controller/UserController.java
    │   │   ├── service/UserService.java      # Business rules, role checks, transactions
    │   │   ├── repository/UserRepository.java
    │   │   ├── model/
    │   │   │   ├── User.java
    │   │   │   ├── BaseEntity.java           # createdAt / updatedAt auditing
    │   │   │   └── enums/UserRole.java       # ADMIN, USER
    │   │   ├── dto/
    │   │   │   ├── request/                  # UserCreateRequest, UserUpdateRequest, ChangePasswordRequest
    │   │   │   └── response/                 # UserResponse, ErrorResponse
    │   │   ├── mapper/UserMapper.java        # Entity ↔ DTO conversion
    │   │   ├── security/
    │   │   │   ├── AuthInterceptor.java      # HTTP Basic authentication
    │   │   │   └── AuthenticatedUser.java
    │   │   ├── exception/                    # Domain exceptions + GlobalExceptionHandler
    │   │   └── seeder/DataSeeder.java        # Demo accounts on first startup
    │   └── resources/
    │       ├── db.properties.example         # Copy to db.properties (git-ignored)
    │       └── logback.xml
    └── test/
        ├── java/org/spring/
        │   ├── UserApiIntegrationTest.java       # MockMvc integration tests
        │   ├── service/UserServiceTest.java      # Mockito unit tests
        │   └── exception/GlobalExceptionHandlerTest.java
        └── resources/db.properties               # Test-only H2 config (committed, no secrets)
```

**Descriptions:**

-   **config/**: All manual Spring wiring — the point of the project. Root and web contexts are kept separate, as in a classic Spring MVC application.
-   **controller/**: One `@RestController` under `/api/users`; thin, delegates everything to the service.
-   **service/**: Role enforcement, duplicate-email checks, soft deletion, password change; transactional boundary.
-   **repository/**: `JpaRepository` interface with derived queries filtered on `active = true`.
-   **dto/ + mapper/**: The API only ever exposes DTOs, never the entity — passwords cannot leak.
-   **security/**: Basic-auth interceptor that authenticates each request and attaches the caller (id + role) to it.
-   **exception/**: Domain exceptions plus the single `@RestControllerAdvice` producing the uniform error format.

---

## <div id="architecture">🏗 Architecture & Data Model</div>

```
HTTP request
   │
   ▼
AuthInterceptor (/api/**) ── HTTP Basic checked against DB, caller (id + role) attached to request
   │
   ▼
UserController (/api/users) ── thin @RestController, DTOs in/out, Bean Validation
   │
   ▼
UserService ── business rules, ADMIN vs. self authorization, @Transactional boundary
   │
   ▼
UserRepository (Spring Data JPA, derived queries filtered on active = true)
   │
   ▼
Hibernate ORM ── HikariCP pool ── database (H2 by default)
```

Two Spring contexts, wired by hand (no Spring Boot, no `web.xml`): the **root context** (`RootConfig` + `JpaConfig` + `SecurityConfig`: services, seeder, DataSource, `EntityManagerFactory`, transaction manager, BCrypt encoder) and the **web context** (`WebConfig`: controllers, exception handler, auth interceptor), with the `DispatcherServlet` registered programmatically by `SpringMvcInitializer`.

**Entity — `User` (table `users`, extends `BaseEntity`):**

| Field | Type | Constraints / notes |
| ----- | ---- | ------------------- |
| `id` | `Long` | Primary key, generated |
| `name` | `String` | Not null |
| `email` | `String` | Not null, **unique** (login identifier) |
| `hashedPassword` | `String` | Not null; BCrypt hash only, never returned by the API |
| `role` | `UserRole` enum (`ADMIN` / `USER`) | Stored as string (`EnumType.STRING`) |
| `active` | `boolean` | Not null; `false` = soft-deleted (cannot log in, invisible to lookups) |
| `createdAt` / `updatedAt` | timestamps (`BaseEntity`) | Maintained automatically via `@PrePersist` / `@PreUpdate` |

Request DTOs are Java records (`UserCreateRequest`, `UserUpdateRequest`, `ChangePasswordRequest`) with Bean Validation: non-blank name, valid email, password 8–72 characters, role required on creation. Responses use `UserResponse` / `ErrorResponse` — the entity itself is never serialized.

---

## <div id="getting-started">🚀 Getting Started (How to Run)</div>

Everything needed to run the API from scratch is below. The default setup needs **no external database**: the example configuration uses an in-memory H2 database whose schema Hibernate creates automatically.

### Prerequisites

| Requirement | Version | Notes |
| ----------- | ------- | ----- |
| JDK | **17 or higher** (21 LTS recommended) | The Maven compiler plugin targets `release 17`; records are used for DTOs |
| Maven | **3.9+** | Builds the WAR and runs the tests; dependencies download from Maven Central on first build (internet required once) |
| Servlet container | **Jakarta Servlet 6.1** — e.g. **Apache Tomcat 11** | The servlet API is a `provided` dependency, so the container must supply it. Tomcat 9 (javax) and 10.1 (Servlet 6.0) are **not** sufficient |
| Git | any recent version | Only to clone (a ZIP download works too) |
| curl or Postman | optional | For the verification calls; a ready-made Postman collection is in `postman/` |
| Database | **none by default** | In-memory H2 out of the box; an external database is optional (see below) |

Verify your toolchain first:

```bash
java -version    # 17 or higher
mvn -version     # 3.9 or higher, and it must report the same JDK 17+
```

If Maven reports an older JDK than `java -version`, fix `JAVA_HOME` — Maven uses it, your shell may not.

### Step 1 — Get the code

```bash
git clone https://github.com/Sami-Regragui-Work/User-Management-API.git
cd User-Management-API
```

### Step 2 — Create the database configuration (required pre-configuration)

The application loads `classpath:db.properties` at startup and **fails to start without it**. The real file is git-ignored; create it from the committed example:

```bash
cp src/main/resources/db.properties.example src/main/resources/db.properties
```

Windows (PowerShell): `Copy-Item src/main/resources/db.properties.example src/main/resources/db.properties`

The example is ready to run as-is — no values need changing for a first launch:

```properties
db.url=jdbc:h2:mem:uma_db;DB_CLOSE_DELAY=-1
db.username=sa
db.password=
db.driver_class_name=org.h2.Driver
hibernate.hbm2ddl.auto=update
hibernate.show_sql=false
```

What each property does:

| Property | Meaning |
| -------- | ------- |
| `db.url` | JDBC URL. Default: in-memory H2 database `uma_db`, kept alive for the JVM's lifetime (`DB_CLOSE_DELAY=-1`) |
| `db.username` / `db.password` | Database credentials (H2 defaults above; use your own placeholders/values for an external DB — never commit real ones) |
| `db.driver_class_name` | JDBC driver class; must match a driver on the classpath |
| `hibernate.hbm2ddl.auto` | `update` = Hibernate creates/updates the schema (the `users` table) automatically at startup |
| `hibernate.show_sql` | Set to `true` to log generated SQL while developing |

No database or schema creation is needed with the defaults: H2 starts empty, Hibernate creates the table, and the seeder inserts the demo accounts (Step 5).

**Optional — use an external database instead** (e.g. MySQL/PostgreSQL):

1.  Create an empty database and a user for the application in your DBMS, e.g. `CREATE DATABASE <your_database>;` plus a user with rights on it. You do **not** create tables — `hbm2ddl.auto=update` does that.
2.  Add that database's JDBC driver as a dependency in `pom.xml` (only the H2 driver is bundled).
3.  Edit `db.properties` with placeholders replaced by your values, for example:
    ```properties
    db.url=jdbc:<vendor>://<host>:<port>/<your_database>
    db.username=<your_db_username>
    db.password=<your_db_password>
    db.driver_class_name=<vendor JDBC driver class>
    hibernate.hbm2ddl.auto=update
    hibernate.show_sql=false
    ```

### Step 3 — Run the tests and build the WAR

```bash
mvn test        # 29 tests; self-contained — uses src/test/resources/db.properties (in-memory H2),
                # so it works from a fresh clone even before Step 2
mvn package     # produces target/user-management.war
```

(`mvn clean package` also runs the tests; add `-DskipTests` only if you deliberately want to skip them.)

### Step 4 — Deploy to Tomcat and start it

Copy the WAR into Tomcat's `webapps/` directory and start Tomcat:

```bash
cp target/user-management.war <tomcat-home>/webapps/
<tomcat-home>/bin/catalina.sh run     # Linux/macOS; use catalina.bat on Windows
```

-   **Port:** `8080` by default (Tomcat's HTTP connector; change it in `<tomcat-home>/conf/server.xml` if 8080 is taken).
-   **Context path:** `/user-management`, taken from the WAR file name. Renaming the WAR changes the base URL (deploying as `ROOT.war` would serve it at `/`).
-   **Base URL:** `http://localhost:8080/user-management` — the API itself lives under `/api/users`.

Watch the Tomcat log for a clean startup (Spring contexts initializing, no stack traces). There is no home page or Swagger UI — hitting `/` is not a health check; use the verification calls below.

### Step 5 — Seeded demo accounts

On startup, **only if the `users` table is empty**, `DataSeeder` (`src/main/java/org/spring/seeder/DataSeeder.java`) inserts:

| Email | Role | State |
| ----- | ---- | ----- |
| `admin@example.com` | `ADMIN` | active |
| `user1@example.com` | `USER` | active |
| `user2@example.com` | `USER` | active |
| `d_user@example.com` | `USER` | **deactivated** (`active = false`, cannot authenticate — exists to exercise the `401` case) |

The demo passwords are defined in `DataSeeder.java` — read them there; they are intentionally not printed in this README. These are local-demo credentials only: never deploy them anywhere reachable, and note that with the default in-memory H2 they are re-seeded on every restart, while with a persistent database they are seeded once and then whatever you change (e.g. a changed password) persists.

---

## <div id="verification">✅ Verification</div>

Replace `<admin-password>` with the admin demo password from `DataSeeder`. All calls target the default base URL.

1.  **Unauthenticated request is refused (`401`):**
    ```bash
    curl -i http://localhost:8080/user-management/api/users
    ```
2.  **Admin can list users (`200`, JSON array including the seeded active accounts):**
    ```bash
    curl -u admin@example.com:<admin-password> \
      http://localhost:8080/user-management/api/users
    ```
3.  **Self-service profile (`200`):**
    ```bash
    curl -u admin@example.com:<admin-password> \
      http://localhost:8080/user-management/api/users/me
    ```
4.  **A regular user is refused on admin endpoints (`403`)** — repeat call 2 with `user1@example.com` and its demo password.
5.  **Create a user (`201`)** with the example in [API Endpoints](#api-endpoints), then list again to see it; creating it a second time returns `409 Conflict` (duplicate email).

**Postman alternative:** import the collection under `postman/collections/` and set the `baseUrl` global (`postman/globals/workspace.globals.yaml`) to `http://localhost:8080/user-management`. The collection covers admin flows, `/me` flows, and the error cases (`400`/`401`/`403`/`404`/`405`/`409`/`415`).

---

## <div id="api-endpoints">🔌 API Endpoints</div>

Base path: `/api/users` (under the `user-management` context path). **Every endpoint requires HTTP Basic authentication.**

| Method | Endpoint | Access | Description | Success |
| ------ | -------- | ------ | ----------- | ------- |
| `POST` | `/api/users` | ADMIN | Create a user (`name`, `email`, `password`, `role`) | `201` |
| `GET` | `/api/users` | ADMIN | List active users by id; optional `?size=&page=` pagination (no `size` = all, `size` max 100, invalid values → `400`) | `200` |
| `GET` | `/api/users/{id}` | ADMIN | Get one active user by id | `200` |
| `PUT` | `/api/users/{id}` | ADMIN | Update a user's `name` and `email` | `200` |
| `DELETE` | `/api/users/{id}` | ADMIN | Deactivate a user (soft delete; own account / last active admin → `409`) | `204` |
| `GET` | `/api/users/me` | Any authenticated | Get your own profile | `200` |
| `PUT` | `/api/users/me` | Any authenticated | Update your own `name` and `email` | `200` |
| `PATCH` | `/api/users/me/password` | Any authenticated | Change your password (`currentPassword`, `newPassword`) | `204` |

**Example — create a user:**

```bash
curl -u admin@example.com:<admin-password> \
  -H "Content-Type: application/json" \
  -d '{"name":"Jane Doe","email":"jane@example.com","password":"a-strong-password","role":"USER"}' \
  http://localhost:8080/user-management/api/users
```

**User response** (passwords are never returned):

```json
{
  "id": 5,
  "name": "Jane Doe",
  "email": "jane@example.com",
  "role": "USER",
  "active": true,
  "createdAt": "2026-12-16T10:15:30Z",
  "updatedAt": "2026-12-16T10:15:30Z"
}
```

**Error response** (same shape for every error; `fieldErrors` only on validation failures):

```json
{
  "timestamp": "2026-12-16T10:15:30Z",
  "status": 409,
  "error": "Conflict",
  "message": "This email already exist",
  "path": "/user-management/api/users"
}
```

---

## <div id="testing">🧪 Testing & CI</div>

-   **29 automated tests**, run with `mvn test` (Surefire). They are self-contained from a fresh clone: `src/test/resources/db.properties` (committed, in-memory H2, no secrets) takes precedence on the test classpath, so no local `db.properties` is required.
    -   `UserServiceTest` — 10 Mockito unit tests for the service layer (role checks, duplicate email, soft deletion and its guards, password change).
    -   `UserApiIntegrationTest` — 18 MockMvc integration tests over the full web layer (authentication, authorization, pagination and its validation, email normalization, conflicts, unknown-endpoint `404`, error format).
    -   `GlobalExceptionHandlerTest` — 1 unit test proving a unique-constraint violation (concurrent duplicate email) maps to `409`, not `500`.
-   The Postman collection under `postman/` covers the same surface manually, including every documented error status.
-   **CI:** GitHub Actions (`.github/workflows/ci.yml`) runs `mvn -B verify` on Temurin JDK 21 with Maven dependency caching, on every push to `main` and every pull request. There is no Docker setup; deployment is a manual WAR copy (Step 4).

---

## <div id="troubleshooting">🛠 Troubleshooting & Pitfalls</div>

| Symptom | Cause & fix |
| ------- | ----------- |
| Startup fails: `db.properties` not found / placeholder `db.url` unresolved | Step 2 was skipped. Create `src/main/resources/db.properties` from the `.example` file, then rebuild/redeploy the WAR. |
| `404` on every API call | Wrong context path: the base URL includes the WAR name — `http://localhost:8080/user-management/api/users`, not `/api/users` alone (unless you deployed as `ROOT.war`). Also confirm Tomcat actually deployed the WAR (check its log). |
| Deployment fails / `NoClassDefFoundError` for `jakarta.servlet.*` | Container too old: you need Jakarta Servlet 6.1 (Tomcat 11). Tomcat 9 uses `javax.*` and cannot run this WAR. |
| Port 8080 already in use | Another process (often a previous Tomcat) holds it: stop it, or change the connector port in `<tomcat-home>/conf/server.xml` and adjust the base URL / Postman `baseUrl`. |
| `401` with correct-looking credentials | Wrong demo password (check `DataSeeder`), the account is deactivated (e.g. `d_user@example.com`), or — on a persistent database — the password was changed earlier and the seeder did not re-run because the table was not empty. |
| Data disappears on restart | Expected with the default in-memory H2. Use an external database (Step 2, optional) for persistence. |
| Demo accounts not re-created after you deleted/changed them | By design: the seeder only runs when the `users` table is empty. Empty the table (or restart with in-memory H2) to re-seed. |
| `415 Unsupported Media Type` on POST/PUT/PATCH | Missing `Content-Type: application/json` header. |
| `400` with `fieldErrors` | Bean Validation failed (blank name, malformed email, password outside 8–72 chars, missing role) — the response body names each offending field. |
| Maven builds with the wrong Java version | `JAVA_HOME` points to an older JDK than your shell's `java`. Align both to JDK 17+. |

---

## <div id="limitations">⚠️ Known Limitations</div>

-   **HTTP Basic auth** on every request (credentials checked against the database each time) — fine for learning and local use; a production API would use HTTPS plus a token/session mechanism. Never send these credentials over plain HTTP outside localhost.
-   **No Spring Security filter chain** by design: authentication is a custom interceptor, authorization lives in the service layer; only BCrypt hashing comes from Spring Security Crypto.
-   Default storage is **in-memory H2** (data lost on restart) unless you configure an external database.
-   No Docker image yet (CI exists — see [Testing & CI](#testing)); deployment is a manual WAR copy to a servlet container.
-   Single-resource API (users only): no password-reset flow, no email verification, no audit log beyond `createdAt`/`updatedAt`.

---

## <div id="performance-criteria">⚙️ Performance Criteria</div>

-   Every `/api/**` request is authenticated; admin operations are additionally role-checked in the service layer.
-   Passwords exist only as BCrypt hashes and never appear in any response.
-   Email uniqueness holds even under races, thanks to the database constraint behind the service check.
-   Deactivated users are invisible to lists and lookups and cannot authenticate, while their data remains traceable.
-   All errors share one documented JSON format with the correct HTTP status code.
-   Behavior is locked in by 29 unit and integration tests (run in CI on JDK 21), and exercised manually through the Postman collection.

---

## <div id="implemented-user-stories">✅ Implemented User Stories</div>

**As an admin:**

-   I can create user accounts with a role.
-   I can list active users, with optional pagination.
-   I can view and update any user's profile.
-   I can deactivate an account without physically deleting it.

**As a regular user:**

-   I can view and update my own profile.
-   I can change my password after proving the current one.
-   I am refused (`403`) on admin endpoints, and (`401`) when unauthenticated or deactivated.

**As a developer studying Spring:**

-   I can see exactly what Spring Boot normally auto-configures, declared explicitly: DataSource, EntityManagerFactory, transaction manager, DispatcherServlet, and the root/web context split.

---

## <div id="author">👤 Author</div>

Sami Regragui  
GitHub: [@Sami-Regragui-Work](https://github.com/Sami-Regragui-Work)

---

## <div id="license">📄 License</div>

Educational and portfolio use.

---

**Tech stack:** Java 17 | Spring Core / MVC 7 (no Spring Boot) | Spring Data JPA + Hibernate | H2 + HikariCP | BCrypt | Maven WAR | JUnit 5 / Mockito / MockMvc  
**Goal:** A complete, honestly-secured user management API that also shows how Spring is wired by hand, without auto-configuration.
