# CliniCel — AI-Integrated Hospital Management System

[![CI/CD](https://github.com/yemom/ent-project/actions/workflows/ci-cd.yml/badge.svg)](https://github.com/yemom/ent-project/actions/workflows/ci-cd.yml)

**CliniCel** is a full-stack hospital management platform designed to help healthcare facilities organize clinical and administrative operations through a centralized, secure, and role-based digital system.

The platform brings together patient management, appointment scheduling, medical records, prescriptions, pharmacy operations, laboratory workflows, billing, notifications, and operational insights. It also introduces a privacy-aware AI assistant that supports authorized clinical documentation and appointment workflows while keeping healthcare professionals in control of important decisions.

The project addresses a common problem in healthcare facilities: fragmented information and manually coordinated workflows make it difficult to manage patients, coordinate departments, maintain accurate records, and provide timely services.

Rather than treating these activities as separate applications, CliniCel connects them through a unified backend, shared data model, and role-specific user interfaces.

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [Core Features](#core-features)
- [User Roles](#user-roles)
- [AI Integration](#ai-integration)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Configuration](#environment-configuration)
- [Running with Docker](#running-with-docker)
- [Testing and Quality Assurance](#testing-and-quality-assurance)
- [Security and Privacy](#security-and-privacy)
- [Deployment](#deployment)
- [Project Documentation](#project-documentation)
- [Current Limitations](#current-limitations)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## The Problem

Healthcare facilities handle several interconnected processes every day. When these processes rely on disconnected systems or manual record keeping, operational problems can arise.

CliniCel focuses on addressing the following challenges:

| Healthcare challenge | Problem addressed by CliniCel |
|---|---|
| Fragmented patient information | Centralized patient profiles and medical records |
| Appointment coordination | Digital scheduling, availability management, and conflict prevention |
| Limited clinical information access | Role-authorized access to relevant patient information |
| Disconnected departments | Integrated doctor, nursing, laboratory, pharmacy, and billing workflows |
| Prescription management difficulties | Digital prescription and pharmacy order workflows |
| Manual laboratory coordination | Structured laboratory operations and critical-result workflows |
| Billing and payment tracking | Centralized billing, payment, and receipt management |
| Limited operational visibility | Dashboards, operational information, and historical appointment insights |
| Repetitive clinical documentation | AI-assisted drafting with human verification |
| Weak accountability | Role-based authorization and audit logging |

## The Solution

CliniCel provides a centralized hospital management environment where authorized users can perform their responsibilities through dedicated workflows.

The system connects clinical and administrative operations:

1. Patients can register, manage their profiles, and interact with appointment services.
2. Reception and administrative staff can coordinate patient registration and appointments.
3. Doctors can manage schedules, review authorized patient records, and work with clinical documentation.
4. Nurses can access relevant patient information and record nursing observations.
5. Laboratory personnel can manage laboratory workflows and critical results.
6. Pharmacists can manage prescription orders and pharmacy inventory.
7. Cashiers can handle billing, payments, and receipts.
8. Hospital administrators can oversee operational activities and manage authorized users.
9. Authorized clinicians can use AI-assisted workflows to prepare documentation drafts and appointment proposals.

The objective is to reduce disconnected workflows, improve information organization, support accountability, and make hospital operations easier to coordinate.

---

## Core Features

### 1. Patient Management

- Patient registration and profile management.
- Centralized patient information.
- Patient record access based on authorization.
- Patient search and management workflows.
- Patient-specific appointment and medical history access.

### 2. Appointment Management

- Appointment scheduling and management.
- Doctor availability and scheduling workflows.
- Appointment booking and cancellation.
- Appointment conflict validation.
- Appointment status tracking.
- AI-assisted appointment proposals with explicit confirmation and rejection workflows.

The backend also includes a PostgreSQL constraint designed to prevent overlapping active appointments for the same doctor.

### 3. Medical Records Management

- Digital medical record creation and management.
- Authorized access to clinical information.
- Structured clinical documentation workflows.
- Medical history access.
- Nursing observations and related clinical information.

### 4. Doctor and Staff Management

- Doctor profiles and management.
- Doctor availability and scheduling.
- Role-based staff access.
- Dedicated dashboards and workflows.
- Administrative user management.

### 5. Prescription and Pharmacy Management

- Prescription management.
- Prescription order workflows.
- Pharmacy-specific interfaces.
- Pharmacy inventory-related operations.
- Role-restricted prescription and pharmacy access.

### 6. Laboratory Management

- Laboratory workflow management.
- Laboratory technician access.
- Laboratory result handling.
- Critical-result workflows.
- Role-restricted laboratory operations.

### 7. Billing and Payment Management

- Billing workflows.
- Payment recording.
- Receipt management.
- Payment validation.
- Overpayment rejection checks.

### 8. Notifications and Audit Logging

- Application notification workflows.
- Operational event tracking.
- Audit records for important activities.
- Role-aware access to application functionality.

### 9. Dashboards and Operational Insights

- Role-specific dashboards.
- Appointment-related operational information.
- Historical appointment data analysis.
- Date-filtered appointment insights.
- Role-authorized operational summaries.

---

## User Roles

CliniCel uses role-based access control (RBAC) to separate responsibilities and restrict access to protected resources.

| Role | Main responsibilities |
|---|---|
| Super Admin | System-level administration and privileged management |
| Hospital Administrator | Hospital operations and administrative management |
| Doctor | Appointments, patient records, clinical workflows, and documentation |
| Nurse | Nursing observations and authorized patient information |
| Patient | Personal profile, appointments, and authorized medical information |
| Laboratory Technician | Laboratory workflows and result management |
| Pharmacist | Prescription orders and pharmacy operations |
| Cashier | Billing, payments, and receipts |
| Receptionist / Front Desk | Patient registration and appointment coordination |

Authorization is enforced by the backend. Frontend route protection is used to improve navigation and user experience, but it is not treated as a replacement for server-side security.

---

## AI Integration

One of CliniCel's distinguishing features is its privacy-aware AI integration.

The AI functionality is designed to assist healthcare professionals with selected tasks rather than replace clinical judgment.

### AI-assisted clinical documentation

Authorized clinicians can use the assistant to prepare documentation drafts using patient information they are already permitted to access.

Potential workflows include:

- Visit-summary drafting.
- Clinical handover preparation.
- Structured documentation assistance.
- Contextual information retrieval from authorized records.

**Human verification is required.** AI-generated content is a draft and must be reviewed by a qualified healthcare professional.

### AI-assisted appointment workflows

The system includes appointment proposal workflows that support:

- Creating appointment proposals.
- Viewing pending proposals.
- Reviewing proposal details.
- Explicit confirmation or rejection.
- Handling expired proposals and scheduling conflicts.

The backend rechecks permissions during important proposal operations. Patients are restricted to their own appointment proposal workflows.

### Operational insights

The application also provides role-scoped operational information and historical appointment insights.

These capabilities are intended to help users understand available operational data without presenting unsupported predictions as established facts.

### AI architecture

The backend uses a provider-adapter approach to support configurable AI services.

Supported integration approaches include:

- Local Ollama-compatible providers.
- OpenAI-compatible API providers.
- Configurable provider endpoints and model names.

AI provider credentials remain on the backend and are not exposed to the browser.

The system is designed to return an explicit unavailable state when a provider cannot be reached instead of presenting a fabricated response.

**AI safety principles:**

- Role-authorized data retrieval.
- Patient ownership validation.
- Server-side permission checks.
- Configurable provider access.
- Human review of clinical drafts.
- No autonomous diagnosis or prescription creation.
- No automatic clinical changes without explicit confirmation.

---

## Technology Stack

CliniCel uses a modern full-stack architecture built around Java, Spring Boot, React, Next.js, and PostgreSQL.

### Backend

| Technology | Purpose |
|---|---|
| Java 21 | Primary backend programming language |
| Spring Boot 3.x | Backend application framework |
| Spring Security | Authentication and authorization |
| JWT | Stateless authentication |
| Spring Data JPA | Database access and persistence |
| Hibernate | Object-relational mapping |
| PostgreSQL | Primary relational database |
| Flyway | Version-controlled database migrations |
| H2 | In-memory testing database |
| Maven | Dependency management and build automation |
| Lombok | Boilerplate reduction |
| SpringDoc OpenAPI | API documentation |
| JUnit 5 | Backend testing |
| Mockito | Unit testing and mocking |
| Testcontainers | Database integration testing |
| JaCoCo | Code coverage reporting |

### Frontend

| Technology | Purpose |
|---|---|
| Next.js App Router | Frontend application framework |
| React 19 | Component-based user interfaces |
| TypeScript | Static typing |
| Tailwind CSS | Utility-first styling |
| Radix UI | Accessible UI primitives |
| Lucide Icons | Interface icons |
| TanStack Query | Server-state management and caching |
| Axios | HTTP communication |
| React Hook Form | Form management |
| Zod | Schema validation |
| Zustand | Client-side state management |
| Recharts | Data visualization |
| Framer Motion | Interface animations |
| Playwright | Browser-based end-to-end testing |

### Infrastructure and DevOps

| Technology | Purpose |
|---|---|
| Docker | Application containerization |
| Docker Compose | Multi-service local environments |
| Nginx | Reverse proxy and request routing |
| Git and GitHub | Version control and collaboration |
| GitHub Actions | Continuous integration and delivery |
| GitHub Container Registry | Container image storage |
| Render | Backend deployment configuration |
| Vercel | Frontend deployment |

### AI Integration

| Technology | Purpose |
|---|---|
| Ollama | Local model serving |
| OpenAI-compatible APIs | External AI provider integration |
| Provider adapter architecture | Configurable AI integration |
| Spring Boot services | Server-side authorization and AI orchestration |

---

## System Architecture

CliniCel follows a layered backend architecture and a feature-oriented frontend structure.

```text
                    USER
                      |
                      v
          Next.js / React / TypeScript
                      |
             HTTPS / REST API
                      |
                      v
          Spring Security + JWT
                      |
             Role-Based Access
                      |
                      v
              REST Controllers
                      |
                      v
               Service Layer
                      |
           +----------+----------+
           |          |          |
           v          v          v
       Patient    Appointment  Clinical
       Services    Services    Services
           |          |          |
           +----------+----------+
                      |
                      v
              Spring Data JPA
                      |
                      v
                 PostgreSQL
                      |
               Flyway Migrations

       Additional integrations:
       - Redis
       - AI provider adapters
       - Email services
       - Docker / Nginx
```

### Architectural principles

- Separation of concerns.
- Layered application architecture.
- DTO-based API communication.
- Service-oriented business logic.
- Repository-based persistence.
- Centralized authentication and authorization.
- Version-controlled database migrations.
- Environment-specific configuration.
- Explicit AI provider boundaries.

---

## Project Structure

The repository is organized into application, infrastructure, and documentation directories.

```text
ent-project/
│
├── .github/
│   └── workflows/
│       └── ci-cd.yml
│
├── clinic/
│   ├── backend/
│   │   ├── src/
│   │   │   ├── main/
│   │   │   │   ├── java/com/clinic/
│   │   │   │   │   ├── ai/
│   │   │   │   │   ├── config/
│   │   │   │   │   ├── controller/
│   │   │   │   │   ├── dto/
│   │   │   │   │   ├── entity/
│   │   │   │   │   ├── exception/
│   │   │   │   │   ├── mail/
│   │   │   │   │   ├── mapper/
│   │   │   │   │   ├── repository/
│   │   │   │   │   ├── security/
│   │   │   │   │   ├── service/
│   │   │   │   │   └── validation/
│   │   │   │   │
│   │   │   └── resources/
│   │   │       └── db/migration/
│   │   │
│   │   ├── src/test/
│   │   ├── pom.xml
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── frontend/
│   │   ├── src/
│   │   │   ├── app/
│   │   │   ├── components/
│   │   │   ├── features/
│   │   │   ├── hooks/
│   │   │   ├── lib/
│   │   │   ├── providers/
│   │   │   ├── services/
│   │   │   ├── store/
│   │   │   ├── styles/
│   │   │   └── types/
│   │   │
│   │   ├── public/
│   │   ├── e2e/
│   │   ├── package.json
│   │   ├── Dockerfile
│   │   └── README.md
│   │
│   ├── docker-compose.yml
│   ├── docker-compose.prod.yml
│   ├── DEPLOY.md
│   ├── CI_CD.md
│   └── runtime-validation-report.md
│
├── negixs/
│   └── nginx.conf
│
├── GRADUATION_PROJECT.md
├── Dockerfile
├── docker-compose.yml
├── render.yaml
└── README.md
```

---

## Getting Started

Follow these steps to run the application locally.

### Prerequisites

Install the following tools:

- Java Development Kit (JDK) 21.
- Maven 3.9 or later.
- Node.js 20 or later.
- npm.
- PostgreSQL.
- Git.
- Docker and Docker Compose (recommended for local infrastructure).

### 1. Clone the repository

```bash
git clone https://github.com/yemom/ent-project.git

cd ent-project
```

### 2. Start the database and supporting services

You can use the provided Docker Compose configuration.

```bash
docker compose -f clinic/docker-compose.yml up -d
```

Check the service status:

```bash
docker compose -f clinic/docker-compose.yml ps
```

### 3. Configure the backend

Navigate to the backend directory:

```bash
cd clinic/backend
```

Create your local environment configuration using the provided example:

```bash
cp .env.example .env
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure the required database credentials, JWT secret, and other application settings in your local environment.

Never commit real credentials or secret keys.

### 4. Run the backend

```bash
mvn clean install
```

Start the Spring Boot application:

```bash
mvn spring-boot:run
```

The API is configured to use the `/api/v1` API namespace.

### 5. Run the frontend

Open another terminal:

```bash
cd clinic/frontend
```

Install dependencies:

```bash
npm ci
```

Configure the frontend environment in `.env.local`:

```env
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api/v1
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

Use the actual backend URL and port configured for your environment.

Start the development server:

```bash
npm run dev
```

The frontend is normally available at:

```text
http://localhost:3000
```

---

## Environment Configuration

The application uses environment-specific configuration to separate local development, testing, and production settings.

### Backend environment variables

| Variable | Description |
|---|---|
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC connection URL |
| `SPRING_DATASOURCE_USERNAME` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | Database password |
| `APP_JWT_SECRET` | JWT signing secret |
| `APP_JWT_EXPIRATION_MILLIS` | Access-token expiration |
| `APP_JWT_REFRESH_EXPIRATION_MILLIS` | Refresh-token expiration |
| `CORS_ALLOWED_ORIGINS` | Allowed frontend origins |
| `SUPER_ADMIN_NAME` | Initial super administrator name |
| `SUPER_ADMIN_EMAIL` | Initial super administrator email |
| `SUPER_ADMIN_PASSWORD` | Initial super administrator password |
| `AI_ENABLED` | Enables or disables AI functionality |
| `AI_PROVIDER` | Configured AI provider |
| `AI_API_URL` | AI provider endpoint |
| `AI_MODEL` | Selected AI model |
| `AI_API_KEY` | Server-side AI provider credential |
| `AI_ALLOW_IDENTIFIABLE_DATA` | Controls whether identifiable clinical data may be sent to the configured AI host |

### Frontend environment variables

| Variable | Description |
|---|---|
| `NEXT_PUBLIC_API_BASE_URL` | Backend API base URL |
| `NEXT_PUBLIC_APP_URL` | Frontend application URL |

Do not place backend secrets, JWT signing keys, database passwords, or AI provider credentials in `NEXT_PUBLIC_*` variables.

---

## Running with Docker

The repository includes Dockerfiles and Docker Compose configurations for local and production-oriented deployments.

Start the local application stack:

```bash
docker compose -f clinic/docker-compose.yml up -d --build
```

View service logs:

```bash
docker compose -f clinic/docker-compose.yml logs -f
```

Stop the stack:

```bash
docker compose -f clinic/docker-compose.yml down
```

To stop services while retaining persistent database and Redis volumes:

```bash
docker compose -f clinic/docker-compose.yml down
```

To remove persistent volumes as well, use the `-v` option only when you intentionally want to delete local database and Redis data.

---

## Testing and Quality Assurance

Testing is an important part of the project because the system handles sensitive healthcare information and multiple user roles.

### Backend tests

Run backend tests:

```bash
cd clinic/backend

mvn test
```

Run the full Maven verification lifecycle:

```bash
mvn clean verify
```

The backend test strategy includes:

- JUnit 5.
- Mockito.
- Spring MVC tests.
- Repository and persistence tests.
- Security and authorization tests.
- PostgreSQL integration tests.
- Testcontainers-based database tests.
- Flyway migration validation.
- JaCoCo coverage reporting.

### Frontend checks

Run type checking:

```bash
cd clinic/frontend

npx tsc --noEmit
```

Run linting:

```bash
npm run lint
```

Run the production build:

```bash
npm run build
```

### End-to-end tests

Run the Playwright browser tests:

```bash
npm run e2e
```

Run tests in a visible browser:

```bash
npx playwright test --headed
```

The exact Playwright project name and test configuration should be taken from the frontend Playwright configuration.

### Continuous Integration

GitHub Actions automates important validation steps, including:

- Backend tests.
- Frontend dependency installation.
- Type checking.
- Frontend production builds.
- Container image build and publishing workflows.
- Deployment workflows when the required secrets are configured.

---

## Security and Privacy

Healthcare information requires careful access control and protection.

CliniCel includes security mechanisms intended to protect application resources and patient information.

### Authentication

- JWT-based authentication.
- Spring Security integration.
- BCrypt password hashing.
- Configurable token expiration.
- Refresh-token workflows.
- Logout and token invalidation support.

### Authorization

- Role-based access control.
- Protected backend endpoints.
- Method-level authorization.
- Patient ownership checks.
- Role-specific operational capabilities.
- Server-side permission validation for AI workflows.

### Data protection

- PostgreSQL-backed persistence.
- Environment-based secret configuration.
- Configurable CORS origins.
- Restricted AI provider credentials.
- Audit logging for relevant activities.
- Controlled clinical-data access.

### AI privacy

The AI integration is designed to avoid unrestricted access to patient records. The backend retrieves only information authorized for the current user and applies explicit access controls to AI capabilities.

Clinical outputs must be treated as drafts, not as authoritative medical decisions.

**Important:** This project is not a substitute for clinical judgment, professional medical review, security certification, or regulatory compliance assessment. Production healthcare deployment requires additional validation appropriate to the deployment jurisdiction.

---

## Deployment

The repository contains deployment configurations for containerized services and cloud hosting.

Deployment-related files include:

- `render.yaml` — Render service configuration.
- `Dockerfile` — Frontend container build.
- `clinic/backend/Dockerfile` — Backend container build.
- `clinic/frontend/Dockerfile` — Frontend container build.
- `clinic/docker-compose.prod.yml` — Production-oriented container orchestration.
- `negixs/nginx.conf` — Nginx reverse-proxy configuration.
- `.github/workflows/ci-cd.yml` — CI/CD automation.

Before deploying:

1. Configure production PostgreSQL credentials.
2. Generate a strong, unique JWT signing secret.
3. Configure exact production CORS origins.
4. Configure the initial administrator credentials securely.
5. Configure the frontend API URL.
6. Configure email credentials if email functionality is enabled.
7. Configure AI provider settings only when required.
8. Verify Flyway migrations against the target database.
9. Run backend, frontend, and browser-based tests.
10. Validate authentication and authorization using real staging accounts.

See [clinic/DEPLOY.md](clinic/DEPLOY.md) for deployment instructions.

---

## Project Documentation

The repository includes additional documentation for understanding the application and its implementation.

| Document | Description |
|---|---|
| [Graduation Project Guide](GRADUATION_PROJECT.md) | Project definition, AI contribution, architecture, and evaluation criteria |
| [Backend Documentation](clinic/backend/README.md) | Backend architecture, technologies, and setup |
| [Frontend Documentation](clinic/frontend/README.md) | Frontend architecture and project structure |
| [Deployment Guide](clinic/DEPLOY.md) | Deployment configuration and instructions |
| [CI/CD Documentation](clinic/CI_CD.md) | Automated build and deployment workflow |
| [Runtime Validation Report](clinic/runtime-validation-report.md) | Recorded testing evidence, limitations, and outstanding verification |

---

## Current Limitations

CliniCel is an actively developed software project. Its implemented functionality and validation evidence should be distinguished from features that still require additional testing.

The repository's committed runtime validation report identifies several areas requiring further verification:

- The complete Playwright browser suite needs a successful run with valid staging administrator credentials.
- PostgreSQL/Testcontainers concurrency tests need execution in a Docker-enabled environment.
- Appointment proposal persistence and confirmation need full backend-connected browser E2E verification.
- Real Ollama or hosted AI-provider behavior needs production-like validation.
- Actual email delivery needs verification with a configured SMTP provider.
- Production security, privacy, performance, and operational readiness need independent assessment.

A successful compilation or local test run alone does not establish production readiness.

---

## Future Improvements

Potential areas for continued development include:

- More comprehensive hospital reporting and analytics.
- Expanded clinical documentation workflows.
- Improved interoperability with external healthcare systems.
- More extensive audit and monitoring capabilities.
- Additional automated security and performance testing.
- More complete deployment and disaster-recovery procedures.
- Further validation of clinical workflows with qualified healthcare professionals.

---

## Author

**Esrom Basazinaw**

Software Engineer | Full-Stack Developer

GitHub: [@yemom](https://github.com/yemom)

Project Repository: [yemom/ent-project](https://github.com/yemom/ent-project)

---

## License

The project currently identifies itself as proprietary software. Refer to the repository's license and ownership terms before copying, distributing, or using the software commercially.

---

**CliniCel — Connecting Healthcare Workflows Through Secure Software and Responsible AI.**
