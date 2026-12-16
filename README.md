# 👥 User Management API

A REST API for managing user accounts — admin CRUD, self-service profile, password change, role-based access, and soft deletion — built with Spring Core, Spring MVC, and Spring Data JPA **without Spring Boot**: every piece of configuration (DataSource, EntityManagerFactory, DispatcherServlet, transaction manager) is declared manually in Java config, the way Boot's auto-configuration would otherwise hide it.

---

## 📋 Table of Contents

-   [Overview](#overview)
-   [Key Features](#key-features)
-   [Technologies Used](#technologies-used)
-   [Project Structure](#project-structure)
-   [Installation](#installation)
-   [API Endpoints](#api-endpoints)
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
-   List active users sorted by id, optionally paginated with `size` / `page` query parameters.
-   Get, update (name/email), and deactivate any user by id.
-   Deactivation is a soft delete: the row stays in the database, the user disappears from lists and lookups (`404`) and can no longer authenticate.

**3. Self-Service (`/me`)**

-   View your own profile.
-   Update your own name and email.
-   Change your password by providing the current one (wrong current password → `400`).

**4. Validation & Error Handling**

-   Bean Validation on request DTOs: non-blank name, valid email format, password of 8–72 characters, required role.
-   Unique email enforced twice: checked in the service for a clean `409 Conflict`, and guaranteed by a unique column constraint.
-   A central `@RestControllerAdvice` maps every failure to the same error body (`timestamp`, `status`, `error`, `message`, `path`, plus `fieldErrors` for validation): `400` validation / malformed JSON / wrong parameter type / wrong current password, `401`, `403`, `404` user or endpoint, `405`, `409`, `415`, and a logged `500` fallback.

**5. Persistence & Auditing**

-   JPA entity `User` (table `users`) with generated id, unique email, role stored as a string enum, and `active` flag.
-   `createdAt` / `updatedAt` timestamps maintained automatically via `@PrePersist` / `@PreUpdate`.
-   Transactional service layer (`@Transactional`, read-only for queries); derived repository queries such as `findByEmailAndActiveTrue`.
-   Demo accounts (one admin, two users, one deactivated user) seeded on first startup when the table is empty.

**6. Testing & API Collection**

-   21 automated tests: Mockito unit tests for `UserService` and MockMvc integration tests covering auth, roles, pagination, validation, conflicts, and soft deletion.
-   A Postman collection under `postman/` with admin, self-service, and error-case requests.

---

## <div id="technologies-used">💻 Technologies Used</div>

-   **Java 17**: Language level set in the Maven compiler plugin (records for request DTOs)
-   **Spring Framework 7.0.9** (Core + WebMVC): Manual Java config, `DispatcherServlet` registered via `WebApplicationInitializer` — no Spring Boot, no `web.xml`
-   **Spring Data JPA 4.1.1 + Hibernate 7.4**: Repository generation, ORM, transactions
-   **HikariCP 7.1**: Connection pooling
-   **H2 2.5**: Database used by the example configuration (in-memory)
-   **Jackson 2.22** (+ JSR-310 module): JSON serialization, including `Instant` timestamps
-   **Hibernate Validator 9.1**: Bean Validation on DTOs
-   **Spring Security Crypto 7.1**: BCrypt password hashing only — authentication itself is a custom interceptor
-   **Logback**: Logging
-   **Maven**: Build, packaging as a WAR (`user-management.war`)
-   **JUnit 5 + Mockito + Spring Test (MockMvc)**: Unit and integration tests
-   **Postman**: Ready-made request collection

---

## <div id="project-structure">📁 Project Structure</div>

```
User-Management-API/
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
    └── test/java/org/spring/
        ├── UserApiIntegrationTest.java       # MockMvc integration tests
        └── service/UserServiceTest.java      # Mockito unit tests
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

## <div id="installation">📥 Installation</div>

**Requirements:**

-   JDK 17 or higher
-   Maven 3.9+
-   A Jakarta Servlet 6.1-compatible servlet container to deploy the WAR (for example Apache Tomcat 11)

**Steps:**

1. Clone the repository
    ```bash
    git clone https://github.com/Sami-Regragui-Work/User-Management-API.git
    cd User-Management-API
    ```
2. Create the database configuration from the example (the real `db.properties` is git-ignored):
    ```bash
    cp src/main/resources/db.properties.example src/main/resources/db.properties
    ```
    The example uses an in-memory H2 database (`jdbc:h2:mem:uma_db`) with Hibernate `hbm2ddl.auto=update`, so no database setup is needed to try it. Point `db.url`, `db.username`, `db.password`, and `db.driver_class_name` at another database if you prefer.
3. Build the WAR and run the tests:
    ```bash
    mvn test
    mvn package
    ```
4. Deploy `target/user-management.war` to your servlet container. The API is then reachable at:
    ```
    http://localhost:8080/user-management/api/users
    ```
5. Authenticate with HTTP Basic using one of the seeded demo accounts (`admin@example.com` for the admin, `user1@example.com` / `user2@example.com` for regular users; demo passwords are defined in `DataSeeder` and in the Postman collection). Note the seeded accounts are for local demonstration only.

---

## <div id="api-endpoints">🔌 API Endpoints</div>

Base path: `/api/users` (under the `user-management` context path). **Every endpoint requires HTTP Basic authentication.**

| Method | Endpoint | Access | Description | Success |
| ------ | -------- | ------ | ----------- | ------- |
| `POST` | `/api/users` | ADMIN | Create a user (`name`, `email`, `password`, `role`) | `201` |
| `GET` | `/api/users` | ADMIN | List active users by id; optional `?size=&page=` pagination (no `size` = all) | `200` |
| `GET` | `/api/users/{id}` | ADMIN | Get one active user by id | `200` |
| `PUT` | `/api/users/{id}` | ADMIN | Update a user's `name` and `email` | `200` |
| `DELETE` | `/api/users/{id}` | ADMIN | Deactivate a user (soft delete) | `204` |
| `GET` | `/api/users/me` | Any authenticated | Get your own profile | `200` |
| `PUT` | `/api/users/me` | Any authenticated | Update your own `name` and `email` | `200` |
| `PATCH` | `/api/users/me/password` | Any authenticated | Change your password (`currentPassword`, `newPassword`) | `204` |

**Example — create a user:**

```bash
curl -u admin@example.com:<password> \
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

## <div id="performance-criteria">⚙️ Performance Criteria</div>

-   Every `/api/**` request is authenticated; admin operations are additionally role-checked in the service layer.
-   Passwords exist only as BCrypt hashes and never appear in any response.
-   Email uniqueness holds even under races, thanks to the database constraint behind the service check.
-   Deactivated users are invisible to lists and lookups and cannot authenticate, while their data remains traceable.
-   All errors share one documented JSON format with the correct HTTP status code.
-   Behavior is locked in by 21 unit and integration tests, and exercised manually through the Postman collection.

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
