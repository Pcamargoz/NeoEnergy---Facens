# NEO-ENERGY

> 🇺🇸 English · [🇧🇷 Versão em português](README.md)

Back-end application (REST API) for the management of a smart residence oriented toward energy monitoring and irrigation automation. The system models a residential unit and its equipment, allowing each user to administer exclusively the data of their own household and to record, in an automated manner, the water consumption associated with each irrigation cycle.

This project was developed within the scope of **UPX (Usina de Projetos Experimentais)** at **Facens**, an undergraduate project-based learning methodology.

> **Stack:** Spring Boot 4 · Spring Security + JWT (HS256) · JPA/Hibernate · PostgreSQL · Java 21

---

## Table of Contents

- [1. Context and objectives](#1-context-and-objectives)
- [2. Technological foundation](#2-technological-foundation)
- [3. Application architecture](#3-application-architecture)
- [4. Domain model](#4-domain-model)
- [5. Running in a local environment](#5-running-in-a-local-environment)
- [6. Configuration via environment variables](#6-configuration-via-environment-variables)
- [7. Authentication mechanism](#7-authentication-mechanism)
- [8. Endpoint interface](#8-endpoint-interface)
- [9. Deployment (Docker + Render)](#9-deployment-docker--render)
- [10. Supplementary documentation](#10-supplementary-documentation)
- [11. Authorship and credits](#11-authorship-and-credits)

---

## 1. Context and objectives

**NEO-ENERGY** proposes a software solution for the integrated management of a residence connected to three classes of equipment:

- **Solar Panel** (`Psolar`) — device responsible for energy generation.
- **Soil** (`Solo`) — a monitored area whose state may alternate between dry and wet.
- **Irrigator** (`Irrigador`) — equipment that waters a soil and which, once switched on and subsequently switched off, accounts for the accumulated water consumption.

At each activation-and-deactivation cycle of an irrigator, the system records a **Session**, documenting the time interval, the duration, and the volume of water consumed (parameterized at `1.5 L/min`). The system thus constitutes a historical base that enables consumption analysis over time.

Each **user** registers, authenticates by means of JSON Web Tokens (JWT), and administers solely the data bound to their own residence, ensuring **per-user data isolation**.

## 2. Technological foundation

Development relies on the Java/Spring ecosystem, employing the following technologies:

| Layer | Tool | Purpose |
|---|---|---|
| Language | Java 21 | Development platform |
| Framework | Spring Boot 4.0.6 | Web MVC, Data JPA, Validation and Security |
| Authentication | [jjwt](https://github.com/jwtk/jjwt) 0.12.6 | Issuance and validation of JWT tokens (HS256) |
| Persistence | PostgreSQL + Hibernate | Relational database and ORM |
| Mapping | MapStruct 1.6.3 | Conversion between DTOs and entities |
| Boilerplate reduction | Lombok | Compile-time code generation |
| Build automation | Maven (wrapper included) | Compilation and packaging |
| Containerization | Docker (multi-stage) | Packaging for deployment |

## 3. Application architecture

The application adopts a layered organization, promoting separation of concerns and module cohesion. The package structure, under `src/main/java/com/example/NEO_ENERGY`, is as follows:

```
controller/   → REST endpoint exposure layer
service/      → business rules layer (+ validator/)
objects/
  ├── model/       → JPA entities and domain enumerations
  ├── dto/         → data transfer objects (input/output)
  ├── mappers/     → converters generated via MapStruct
  └── repository/  → JPA repositories (+ spec/ for dynamic filtering)
security/     → JWT filter, UserDetails and Spring Security configuration
config/       → DataSource (Hikari) and PasswordEncoder configuration
handler/      → centralized exception handling
exception/    → domain-specific exceptions
```

## 4. Domain model

The relational model expresses the associations between entities through well-defined cardinalities:

```
Usuario  ──(OneToOne)──▶  Casa
                            │
                            ├─(OneToMany)─▶ PsolarEntity    (n panels per house)
                            └─(OneToMany)─▶ SoloEntity       (n soils per house)
                                              │
                                              └─(OneToMany)─▶ IrrigadorEntity
                                                                │
                                                                └─(OneToMany)─▶ SessaoIrrigador
```

The enumerations that compose the domain are:

| Enumeration | Values |
|---|---|
| `STATUS_OBJETOS` | `LIGADO`, `DESLIGADO`, `EM_MANUNTENCAO` |
| `RoleEnum` | `ADMIN`, `NORMAL`, `PRO` |
| `TiposDoSolo` | `SECO`, `MOLHADO` |

## 5. Running in a local environment

### 5.1 Prerequisites

- Java 21 (JDK)
- A running PostgreSQL instance
- Docker (optional, for container-based execution)

### 5.2 Database configuration

Create a PostgreSQL instance (expected local configuration: `localhost:5432/neoenergy`, credentials `postgres/postgres`). The schema is generated automatically by Hibernate through the `ddl-auto: update` directive.

### 5.3 Credential definition

The connection is built programmatically in `DataSourceConfig.java` from environment variables:

```bash
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/neoenergy"
export SPRING_DATASOURCE_USERNAME="postgres"
export SPRING_DATASOURCE_PASSWORD="postgres"
```

### 5.4 Startup

```bash
# Linux/macOS
./mvnw spring-boot:run

# Windows (PowerShell)
.\mvnw.cmd spring-boot:run
```

The application becomes available at `http://localhost:8080`.

### 5.5 Packaging

```bash
./mvnw clean package
java -jar target/NEO-ENERGY-0.0.1-SNAPSHOT.jar
```

## 6. Configuration via environment variables

**Required in a production environment:**

| Variable | Description |
|---|---|
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC URL (`jdbc:postgresql://host:5432/db`) |
| `SPRING_DATASOURCE_USERNAME` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | Database password |
| `APP_JWT_SECRET` | Base64-encoded JWT secret (`openssl rand -base64 32`) |
| `APP_CORS_ALLOWED_ORIGINS` | Origins authorized in CORS (comma-separated) |

**Optional (with default value):**

| Variable | Default |
|---|---|
| `PORT` | `8080` (injected automatically by Render) |
| `SPRING_JPA_DDL_AUTO` | `update` |
| `SPRING_JPA_SHOW_SQL` | `true` (`false` recommended in production) |
| `APP_JWT_EXPIRATION_MS` | `86400000` (24h) |
| `APP_JWT_REFRESH_EXPIRATION_MS` | `604800000` (7 days) |
| `APP_JWT_ISSUER` | `neo-energy` |

## 7. Authentication mechanism

The API operates in a **stateless** fashion. After authentication, the client stores the token and transmits it in the header of every protected request:

```
Authorization: Bearer <token>
```

Authentication flow:

```bash
# 1. Registration (public)
curl -X POST http://localhost:8080/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Pedro","login":"pedro01","senha":"senhaForte123","email":"pedro@example.com"}'

# 2. Authentication (public) → returns { token, refreshToken, tipo, username, role }
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"pedro01","senha":"senhaForte123"}'

# 3. Authenticated request
curl http://localhost:8080/irrigador -H "Authorization: Bearer <token>"
```

Security considerations:

- The access token (JWT) is valid for **24 hours**; the refresh token, for **7 days**, with rotation at each call to `/auth/refresh`.
- Only the routes `POST /auth/**` and `POST /usuarios` (registration) are public; all others require a valid token.
- Passwords are stored using a **BCrypt** hash.

## 8. Endpoint interface

| Resource | Base path |
|---|---|
| Authentication | `POST /auth/login`, `/auth/refresh`, `/auth/logout` |
| Users | `/usuarios` |
| House | `/casa` |
| Solar Panel | `/painel_solar` |
| Soil | `/solo` |
| Irrigator | `/irrigador` (includes `/{id}/ligar` and `/{id}/desligar`) |
| Irrigation sessions | `/sessoes-irrigador` |

**Irrigation cycle** (the system's core functionality):

```bash
# Activation — the client indicates whether weather conditions are suitable
POST /irrigador/{id}/ligar     { "climaApto": true }
# Deactivation — closes the session and accumulates water volume and duration
POST /irrigador/{id}/desligar
# Querying the history and the open session
GET  /sessoes-irrigador/irrigador/{id}
GET  /sessoes-irrigador/irrigador/{id}/aberta
```

## 9. Deployment (Docker + Render)

The repository contains a *multi-stage* `Dockerfile` — the build stage uses the JDK and the Maven Wrapper, whereas the runtime employs only the JRE, executed under a non-privileged user. The Render platform automatically recognizes the Docker runtime, dispensing with manual build and startup commands.

```bash
# Local build and execution via Docker
docker build -t neo-energy .
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:postgresql://host:5432/db" \
  -e SPRING_DATASOURCE_USERNAME="user" \
  -e SPRING_DATASOURCE_PASSWORD="pass" \
  -e APP_JWT_SECRET="$(openssl rand -base64 32)" \
  neo-energy
```

> The Render platform provides the PostgreSQL URL in the format `postgres://user:pass@host:5432/db`. It must be converted to `jdbc:postgresql://host:5432/db`, with the username and password supplied in their respective environment variables.

## 10. Supplementary documentation

The detailed API reference — covering the full set of endpoints, payloads, business rules, error formats, and usage journeys intended for the front-end layer — is available at **[`docs/MVP-API.md`](docs/MVP-API.md)** (written in Portuguese).

## 11. Authorship and credits

Project developed at **UPX (Usina de Projetos Experimentais)**, Facens.

| Author | Role |
|---|---|
| **Pedro Cesar Camargo dos Santos** | UPX group leader |
