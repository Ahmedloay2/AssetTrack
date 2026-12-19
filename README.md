# AssetTrack

**Enterprise asset lifecycle management for inventory, custody, condition, and reporting.**

AssetTrack is a full-stack asset management system for organizations that need to register inventory, allocate equipment to users, track deallocation history, report and resolve condition issues, and monitor warranty and low-stock risks. It provides a role-aware React interface and a stateless Spring Boot API backed by PostgreSQL.

The system distinguishes administrators, managers, and developers. Administrators manage users and have full inventory control, managers operate dashboards and asset allocation workflows, and developers have read access to assets and operational views while remaining restricted from administrative configuration.

## System Architecture

```mermaid
flowchart LR
    Browser["React 19 SPA<br/>Vite + TanStack Query"]

    subgraph Docker["Docker Compose network"]
        Backend["Spring Boot API<br/>Port 8080"]
        PostgreSQL[("PostgreSQL 15")]
        PgAdmin["pgAdmin 4<br/>Port 8081"]
        KeyVolume[("assettrack_keys<br/>RSA key volume")]
        DBVolume[("postgres_data<br/>database volume")]
    end

    SMTP["SMTP provider<br/>Mailtrap-compatible"]
    Schedule["Scheduled jobs<br/>Warranty + low stock"]

    Browser -->|"HTTP /api/v1<br/>Bearer JWT"| Backend
    Backend -->|"JDBC"| PostgreSQL
    PgAdmin -->|"PostgreSQL access"| PostgreSQL
    Backend --- KeyVolume
    PostgreSQL --- DBVolume
    Backend -->|"SMTP"| SMTP
    Schedule -->|"@Scheduled daily"| Backend
```

The Docker Compose file runs the backend, PostgreSQL, and pgAdmin. The React development server is run separately on the host and proxies `/api` to `http://localhost:8080`. The application is also prepared for Kubernetes with a backend Deployment, ClusterIP Service, and Ingress in `k8s/backend.yaml`.

### Repository Structure

| Path | Responsibility |
|---|---|
| [`backend/`](backend/) | Spring Boot 3 API, security, persistence, domain services, scheduled jobs, and tests |
| [`backend/src/main/java/com/assettrack/`](backend/src/main/java/com/assettrack/) | Controllers, JPA entities/repositories, DTOs, mappers, services, JWT/RSA security, exception handling, and seed configuration |
| [`backend/src/main/resources/application.yml`](backend/src/main/resources/application.yml) | Spring datasource, JPA, mail, JWT, alerts, and RSA configuration |
| [`backend/scripts/`](backend/scripts/) | Docker entrypoint, RSA key generation/validation, and JWT helper script |
| [`frontend/`](frontend/) | React 19/Vite SPA, routing, state, API client, UI components, unit tests, and Playwright E2E tests |
| [`frontend/src/pages/`](frontend/src/pages/) | Route-level screens for dashboard, assets, allocations, reports, users, profile, notifications, and support |
| [`frontend/src/components/`](frontend/src/components/) | Reusable domain and layout components |
| [`frontend/src/api/`](frontend/src/api/) | Axios API client and typed service modules |
| [`docs/openapi.yaml`](docs/openapi.yaml) | Static OpenAPI 3.0 API specification |
| [`docs/index.html`](docs/index.html) | Static API documentation page |
| [`docker-compose.yml`](docker-compose.yml) | Backend, PostgreSQL 15, pgAdmin, network, and named-volume topology |
| [`k8s/backend.yaml`](k8s/backend.yaml) | Backend Kubernetes Deployment, Service, and Ingress |
| [`Makefile`](Makefile) | Database, host backend/frontend, and Docker convenience targets |
| [`scripts/load-env.sh`](scripts/load-env.sh) | Shell helper for loading a `.env` file |
| [`.github/workflows/api-testing.yml`](.github/workflows/api-testing.yml) | Schemathesis API conformance testing against `docs/openapi.yaml` |

## Tech Stack

### Backend

- Java 17 language level in Maven, packaged with Java 21 in the Docker image
- Spring Boot 3.3.5
- Spring Web, Spring Data JPA, Spring Security, and OAuth2 Resource Server JWT support
- Hibernate/Jakarta Validation
- MapStruct and Lombok
- SpringDoc OpenAPI/Swagger UI
- Spring Mail
- PostgreSQL JDBC

### Frontend

- React 19 and React Router 6
- Vite 8
- TanStack React Query
- Zustand with persistent authentication state
- Axios request/response interceptors
- React Hook Form and Zod
- Tailwind CSS
- Chart.js and Framer Motion
- Jest, Testing Library, and Playwright

### Data and Storage

- PostgreSQL 15 in Docker
- JPA entities and repositories with `ddl-auto: create-drop`
- PostgreSQL named volume `postgres_data`
- RSA private/public key named volume `assettrack_keys`

### Messaging, Scheduling, and Integrations

- Spring `@Scheduled` daily warranty and low-stock jobs
- In-app notifications
- SMTP email delivery with Mailtrap-compatible configuration
- pgAdmin database administration

### Infrastructure and DevOps

- Docker Compose
- Kubernetes Deployment, Service, and Ingress manifests
- Maven and npm
- GitHub Actions
- Schemathesis property-based API tests

## Core Features and Modules

### Authentication and RBAC

- `POST /api/v1/auth/signup` and `POST /api/v1/auth/login`
- Stateless JWT authentication with RSA public/private keys
- BCrypt password encoding with cost 12
- Method-level Spring Security authorization through `@PreAuthorize`
- `ADMIN`, `MANAGER`, and `DEVELOPER` roles
- Frontend route guards for both authentication and allowed roles

### Asset Lifecycle

- Asset types: laptop, monitor, keyboard, mouse, headset, docking station, and other
- Asset statuses: available, allocated, under repair, decommissioned, spare, and expired
- Registration, search/filtering, updates, deletion, and detail views
- Serial-number uniqueness and warranty/expiration handling

### Allocation and Custody

- Allocate available assets to users in transactions
- Record checkout timestamps and allocation notes
- Prevent conflicting allocations and invalid deallocations
- Return assets and close active allocation records
- Allocation history and global allocation reports

### Condition and Repair Reporting

- Create condition reports for individual assets
- Severity and status workflows
- Manager/admin resolution and report updates
- Report filtering and asset-level history

### Dashboard and Inventory Analytics

- Inventory summary and status distribution
- Recent assets and expiring-warranty listings
- Low-stock inventory checks
- Daily scheduled jobs

### Notifications

- Persisted in-app notifications
- Mark individual notifications or all notifications as read
- Notification preferences
- Email alert delivery for low inventory

### User and Profile Administration

- User search, details, role changes, status changes, and deletion rules
- Email/password/profile operations
- Protection against active-user deletion and self-operation errors
- Paginated APIs and standardized validation errors

## API and Access Overview

The host API is served at:

- **Base URL:** `http://localhost:8080/api/v1`
- **Swagger UI:** `http://localhost:8080/api/v1/swagger-ui/index.html`
- **OpenAPI JSON:** `http://localhost:8080/api/v1/v3/api-docs`
- **Static specification:** [`docs/openapi.yaml`](docs/openapi.yaml)

### Authentication

Send the JWT returned by login as a bearer token:

```http
Authorization: Bearer <access-token>
Content-Type: application/json
```

Public endpoints are signup and login. Protected endpoints require a valid JWT. Spring CORS configuration permits the local Vite origin (`http://localhost:5173`) and the configured hosted origin.

### Pagination

Collection endpoints use Spring Data pagination parameters. The maximum configured page size is 100. Paged responses include the page items and page metadata from `PagedResponse` and `PageMeta`.

### Error Format

Errors use a JSON `ApiError` structure with status, reason, message, request path, timestamp, and optional field validation details.

```json
{
  "timestamp": "2026-01-01T12:00:00Z",
  "status": 400,
  "error": "Bad Request",
  "message": "Validation failed",
  "path": "/api/v1/assets",
  "fieldErrors": [
    {
      "field": "serialNumber",
      "message": "Serial number is required"
    }
  ]
}
```

### RBAC Summary

| Capability | ADMIN | MANAGER | DEVELOPER |
|---|---:|---:|---:|
| Dashboard and inventory analytics | Yes | Yes | No |
| View assets and notifications | Yes | Yes | Yes |
| Create or update assets | Yes | Yes | No |
| Allocate and deallocate assets | Yes | Yes | No |
| Manage condition reports | Yes | Yes | Limited |
| View allocation and condition reports | Yes | Yes | No |
| View and manage users | Yes | View/list | No |
| Change user roles/status or delete users | Yes | No | No |
| Profile/settings pages | Yes | Yes | Yes |
| Support page | Yes | Yes | Yes |

## Getting Started with Docker

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose v2
- 4 GB RAM or more recommended
- A browser

For a host-run frontend or backend, also install:

- Node.js and npm
- Java 21 and Maven

The Java Maven compiler is configured for Java 21, while the Docker build uses the Eclipse Temurin 21 JDK.

### Environment Configuration

This repository does **not** currently include `.env.example`. Docker Compose requires `backend/.env` because `docker-compose.yml` references `./backend/.env`. Create that file manually at `backend/.env` using the following complete safe example:

```dotenv
# Application profile and datasource
SPRING_PROFILES_ACTIVE=dev
SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/assettrack
DB_USERNAME=postgres
DB_PASSWORD=password

# Mail/SMTP (leave placeholders unchanged if email is not needed)
MAILTRAP_HOST=sandbox.smtp.mailtrap.io
MAILTRAP_PORT=2525
MAILTRAP_USERNAME=example_mail_username
MAILTRAP_PASSWORD=example_mail_password
MAIL_FROM=no-reply@assettrack.local

# Scheduled alert settings
ALERTS_LOW_STOCK_THRESHOLD=5
ALERTS_RECIPIENT_EMAIL=admin@example.com

# RSA keys generated by the backend container
ASSETTRACK_KEYS_DIR=/var/assettrack/keys
RSA_PRIVATE_KEY_LOCATION=file:/var/assettrack/keys/private_pkcs8.pem
RSA_PUBLIC_KEY_LOCATION=file:/var/assettrack/keys/public.pem

# Optional token-helper settings
ASSETTRACK_BASE_URL=http://localhost:8080
ASSETTRACK_EMAIL=alice.admin@company.com
ASSETTRACK_PASSWORD=Admin@1234
```

The Compose Postgres service is configured with database `assettrack`, user `postgres`, and password `password`, matching the example above.

For host development, create a root `.env` with at least:

```dotenv
DB_USERNAME=postgres
DB_PASSWORD=password
MAILTRAP_HOST=sandbox.smtp.mailtrap.io
MAILTRAP_PORT=2525
MAILTRAP_USERNAME=
MAILTRAP_PASSWORD=
MAIL_FROM=no-reply@assettrack.local
ALERTS_LOW_STOCK_THRESHOLD=5
ALERTS_RECIPIENT_EMAIL=admin@example.com
```

If you adopt a `.env.example` file, copy it to `.env` with `cp .env.example .env` or the equivalent on your platform, then replace placeholder values.

### Build and Launch

Start PostgreSQL, pgAdmin, and the backend:

```bash
docker compose up --build -d
```

The backend uses `SPRING_PROFILES_ACTIVE=dev`, so `DatabaseSeeder` seeds the database only when the database is empty. JPA is configured with `ddl-auto: create-drop`; the database is recreated from entities when the backend starts, and seeded only by the dev profile.

Check status and logs:

```bash
docker compose ps
docker compose logs -f backend
docker compose logs -f postgres
docker compose logs -f pgadmin
```

Restart or stop the stack:

```bash
docker compose restart backend
docker compose down
```

To remove the database and generated RSA key volumes:

```bash
docker compose down -v
```

Run the frontend separately:

```bash
cd frontend
npm install
npm run dev
```

Vite serves the SPA on `http://localhost:5173` and proxies `/api` requests to port `8080`.

For database-only Docker development:

```bash
docker compose up -d postgres pgadmin
make backend
make frontend
```

Run backend tests and frontend tests with:

```bash
cd backend
mvn test

cd ../frontend
npm test
npx playwright install chromium
npx playwright test
npm run lint
npm run build
```

### Exposed Services and Ports

| Service | Host port | Container port | Local URL or access |
|---|---:|---:|---|
| Spring Boot API | 8080 | 8080 | `http://localhost:8080/api/v1` |
| Swagger UI | 8080 | 8080 | `http://localhost:8080/api/v1/swagger-ui/index.html` |
| PostgreSQL | 5432 | 5432 | `jdbc:postgresql://localhost:5432/assettrack` |
| pgAdmin | 8081 | 80 | `http://localhost:8081` |
| Vite frontend | 5173 | Host process | `http://localhost:5173` |

pgAdmin seed configuration:

- **Email:** `admin@assettrack.com`
- **Password:** `admin`
- PostgreSQL server: `postgres`
- PostgreSQL port: `5432`

## How to Use the System

### Initial Login and Bootstrap

The `dev` and `seed` profiles seed the database automatically if no users exist. No forced password-change flow is implemented.

| Role | Email | Password |
|---|---|---|
| Administrator | `alice.admin@company.com` | `Admin@1234` |
| Manager | `bob.manager@company.com` | `Manager@1234` |
| Developer | `dave.dev@company.com` | `Dev@12345` |

Additional seeded users include another manager and several developers. The seeder can be inspected in [`DatabaseSeeder.java`](backend/src/main/java/com/assettrack/config/DatabaseSeeder.java).

### End-to-End Workflow

1. Start Docker infrastructure and the backend, then start the Vite frontend:

   ```bash
   docker compose up --build -d
   cd frontend
   npm install
   npm run dev
   ```

2. Open `http://localhost:5173` and log in as `alice.admin@company.com` / `Admin@1234`.

3. Open **Dashboard** to review inventory status, recent assets, expiring warranties, and operational metrics.

4. Open **Assets** or **Asset Registration** and register a laptop or other inventory item with a brand, model, serial number, purchase date, and warranty expiration date.

5. Open **Allocations** and select an available asset. Choose a seeded developer or another active user, enter allocation notes, and assign the asset. The asset status changes to `ALLOCATED`.

6. Open the asset detail/history view to confirm the checkout record and allocation history.

7. Submit a condition report for the asset, set the issue description and severity, and use the condition-report workflow to review or resolve it. Managers and administrators can resolve or update reports.

8. Deallocate the asset from the allocation history/action flow. The active allocation receives a return timestamp and the asset returns to `AVAILABLE`.

9. Open **Notifications** to review generated in-app alerts and mark notifications as read.

10. For a manager, use the same dashboard, asset, allocation, spare-laptop, and report views. Developers can view authorized asset and notification views but cannot access admin-only registration or user management routes.

### Login and JWT Helper

The bundled shell helper logs in or, for some compatible setup, attempts signup before returning a JWT:

```bash
./backend/scripts/get-token.sh
```

Override the helper credentials or print a bearer header:

```bash
./backend/scripts/get-token.sh --email alice.admin@company.com --password 'Admin@1234'
./backend/scripts/get-token.sh --print-header
```

The helper uses `http://localhost:8080` by default. Its registration fallback targets `/api/auth/register`, while the current API signup endpoint is `/api/v1/auth/signup`; use the actual signup endpoint when testing registration directly.
