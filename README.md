# ClinicOS — Clinic Management SaaS

A clinic management platform designed to simplify healthcare operations through appointment scheduling, patient management, user administration, and secure data access.

**ClinicOS** is a SaaS project focused on building an organized, intuitive, and scalable solution for small clinics, private practices, and multidisciplinary healthcare centers.

The project follows a modular architecture, with a RESTful backend, relational database, JWT authentication, role-based access control, and multi-tenant data isolation.

---

## Table of Contents

- [Overview](#overview)
- [Project Goals](#project-goals)
- [Current Development Status](#current-development-status)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Environment Variables](#environment-variables)
- [Database Setup](#database-setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Security](#security)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

ClinicOS aims to reduce administrative complexity in healthcare environments by centralizing essential clinic operations within a single platform.

The system is designed around four core principles:

- **Simplicity:** intuitive navigation and straightforward workflows.
- **Performance:** efficient operations and responsive interactions.
- **Intelligence:** organized information and architecture prepared for future automation.
- **Security:** controlled access, authentication, and clinic-level data isolation.

The platform is designed for clinic owners, administrators, receptionists, healthcare professionals, and financial staff.

## Project Goals

- Centralize clinic management operations.
- Simplify patient registration and appointment scheduling.
- Reduce manual administrative tasks.
- Organize clinic users and access permissions.
- Prevent unauthorized access to clinic information.
- Maintain data isolation between different clinics.
- Establish a modular foundation for future features and integrations.

## Current Development Status

**Project stage:** Active Development

ClinicOS is currently under development. The backend contains implemented authentication, patient management, appointment management, user management, and dashboard functionality.

The frontend and additional SaaS modules remain part of the development roadmap.

| Component | Status |
|---|---|
| Backend REST API | Implemented |
| User authentication | Implemented |
| Patient management | Implemented |
| Appointment management | Implemented |
| User management | Implemented |
| Role-based access control | Implemented |
| Clinic data isolation | Implemented |
| Dashboard API | Implemented |
| Automated backend tests | Implemented |
| Frontend application | Planned |
| Financial management | Planned |
| Medical records | Planned |
| AI integrations | Planned |

## Features

### Implemented

**Authentication and Authorization**
- User registration and clinic creation.
- Secure password hashing with bcrypt.
- JWT-based authentication.
- Protected API endpoints.
- Role-based access control (RBAC).
- Permission validation through middleware.

**Patient Management**
- Patient registration.
- Patient listing.
- Patient details retrieval.
- Patient information updates.
- Patient deletion.
- Clinic-level patient data isolation.

**Appointment Management**
- Appointment creation and listing.
- Appointment details retrieval.
- Appointment updates and deletion.
- Appointment status management.
- Professional assignment.
- Appointment duration validation.
- Date and time validation.
- Prevention of overlapping appointments for the same professional.
- Clinic-level appointment isolation.

**User Management**
- User registration and administration.
- User listing and details retrieval.
- User information updates.
- Role management.
- User deletion.
- Clinic-level access restrictions.

**Dashboard**
- Total registered patients.
- Total appointments.
- Total registered users.
- Clinic-specific dashboard information.

### Planned Features

- Complete web application and dashboard interface.
- Financial management.
- Medical records and clinical history.
- Notifications and automated reminders.
- Reports and analytics.
- Global search.
- AI-assisted administrative workflows.
- Additional integrations and automation.

---

## Technology Stack

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| TypeScript | Static typing |
| Express.js 5 | REST API and routing |
| Prisma ORM | Database access and migrations |
| PostgreSQL | Relational database |
| JWT | Authentication |
| bcryptjs | Password hashing |
| Vitest | Automated testing |
| Supertest | HTTP endpoint testing |
| CORS | Cross-origin request handling |
| dotenv | Environment configuration |

### Frontend — Planned

| Technology | Purpose |
|---|---|
| Next.js | Application framework |
| React | User interface |
| TypeScript | Static typing |
| Tailwind CSS | Interface styling |
| Lucide React | Interface icons |
| Axios | HTTP communication |
| React Hook Form | Form management |
| Zod | Data validation |

### Development Tools

- Git and GitHub
- Visual Studio Code
- Figma
- Postman
- npm

---

## Architecture

ClinicOS follows a modular monolithic architecture using a client-server approach.

The backend is organized into functional modules, separating authentication, authorization, business logic, HTTP communication, and database access.

### High-Level Architecture

```mermaid
flowchart TD
    A[Client Application] --> B[REST API]
    B --> C[Express Backend]

    C --> D[Authentication Middleware]
    D --> E[Authorization - RBAC]

    E --> F[Business Modules]

    F --> G[Authentication]
    F --> H[Patients]
    F --> I[Appointments]
    F --> J[Users]
    F --> K[Dashboard]

    G --> L[Prisma ORM]
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M[(PostgreSQL)]
```

### Multi-Tenant Architecture

Each clinic operates within an isolated data context.

The system uses `clinicId` to associate users, patients, and appointments with their respective clinics.

Backend authorization and data access checks ensure that users can only access resources belonging to their clinic and permitted by their roles.

### Database

The relational database is managed using PostgreSQL and Prisma ORM.

Main entities:

- Clinic
- User
- Role
- Permission
- Patient
- Appointment

Database relationships and schema definitions are maintained through Prisma.

---

## Project Structure

```text
Clinic-Schedule-SaaS/
│
├── backend/
│   ├── prisma/
│   │   ├── migrations/
│   │   ├── schema.prisma
│   │   └── seed.ts
│   │
│   ├── src/
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   ├── error.middleware.ts
│   │   │   ├── permission.middleware.ts
│   │   │   └── role.middleware.ts
│   │   │
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── patients/
│   │   │   ├── appointments/
│   │   │   ├── users/
│   │   │   └── dashboard/
│   │   │
│   │   ├── app.ts
│   │   ├── server.ts
│   │   └── prisma.ts
│   │
│   ├── tests/
│   ├── package.json
│   ├── tsconfig.json
│   └── .gitignore
│
├── frontend/
│   └── Docs/
│
├── Design/
│   └── Diagrams/
│
├── Documents/
│   ├── 00-product-vision.md
│   ├── 01-business-model.md
│   ├── 02-personas.md
│   ├── 03-user-journey.md
│   ├── 04-functional-requirements.md
│   ├── 05-non-functional-requirements.md
│   ├── 06-business-rules.md
│   ├── 07-use-cases.md
│   ├── 08-flows.md
│   ├── 09-architecture.md
│   ├── 10-tech-stack.md
│   ├── 11-database-modeling.md
│   ├── 12-api.md
│   ├── 13-authentication.md
│   ├── 14-permissions.md
│   └── 15-design-system.md
│
└── README.md
```

---

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- PostgreSQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Laila-dAM/Clinic-Schedule-SaaS.git
```

Navigate to the project directory:

```bash
cd Clinic-Schedule-SaaS
```

### 2. Access the Backend

```bash
cd backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `backend` directory.

Configure the required variables as described below.

---

## Environment Variables

The backend requires environment variables for database connectivity and JWT authentication.

Create the following configuration:

```env
DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/clinicos?schema=public"

JWT_SECRET="your_secure_secret_key"
```

Replace the database credentials with your local PostgreSQL configuration.

Use a strong, private JWT secret.

**Important:** Never commit `.env` files, credentials, tokens, or other sensitive information to GitHub.

---

## Database Setup

Make sure PostgreSQL is running and the database configured in `DATABASE_URL` exists.

Generate the Prisma Client:

```bash
npx prisma generate
```

Apply the database migrations:

```bash
npx prisma migrate dev
```

Populate the initial database records:

```bash
npx prisma db seed
```

The seed process is configured through the backend package settings.

---

## Running the Application

Start the backend development server:

```bash
npm run dev
```

The API will be available at:

```text
http://127.0.0.1:3000
```

### Health Check

To verify whether the API is running, access:

```http
GET http://127.0.0.1:3000/health
```

Expected response:

```json
{
  "status": "ok",
  "message": "API funcionando"
}
```

---

## API Documentation

The backend exposes RESTful endpoints using JSON for request and response communication.

**Base URL:**

```text
http://127.0.0.1:3000
```

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/register` | Register a user and clinic |
| POST | `/auth/login` | Authenticate a user |

### Patients

| Method | Endpoint | Description |
|---|---|---|
| GET | `/patients` | List patients |
| GET | `/patients/:id` | Retrieve patient details |
| POST | `/patients` | Register a patient |
| PUT | `/patients/:id` | Update patient information |
| DELETE | `/patients/:id` | Delete a patient |

### Appointments

| Method | Endpoint | Description |
|---|---|---|
| GET | `/appointments` | List appointments |
| GET | `/appointments/:id` | Retrieve appointment details |
| POST | `/appointments` | Create an appointment |
| PUT | `/appointments/:id` | Update an appointment |
| PATCH | `/appointments/:id/status` | Update appointment status |
| DELETE | `/appointments/:id` | Delete an appointment |

### Users

| Method | Endpoint | Description |
|---|---|---|
| GET | `/users/me` | Retrieve authenticated user |
| GET | `/users` | List clinic users |
| GET | `/users/:id` | Retrieve user details |
| POST | `/users` | Create a user |
| PUT | `/users/:id` | Update user information |
| DELETE | `/users/:id` | Delete a user |

### Dashboard

| Method | Endpoint | Description |
|---|---|---|
| GET | `/dashboard` | Retrieve clinic statistics |

### System

| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Check API availability |
| GET | `/me` | Retrieve authenticated user context |

Protected endpoints require a valid JWT.

Include the token in the Authorization header:

```http
Authorization: Bearer YOUR_ACCESS_TOKEN
```

For detailed request formats, permissions, and endpoint specifications, see [API Documentation](Documents/12-api.md).

---

## Testing

The backend uses Vitest and Supertest for automated testing.

Run the test suite:

```bash
npm test
```

The implemented test coverage includes scenarios involving:

- API endpoint behavior.
- Appointment validation.
- Appointment date and time restrictions.
- Appointment status transitions.
- Appointment scheduling conflicts.
- Patient and appointment access isolation between clinics.
- Appointment creation, updates, and deletion.

Tests are continuously expanded as new functionality is implemented.

---

## Security

Security is a fundamental architectural concern in ClinicOS.

Current security mechanisms include:

- JWT-based authentication.
- Password hashing with bcryptjs.
- Role-Based Access Control (RBAC).
- Permission validation through backend middleware.
- Clinic-level data isolation.
- Protected API endpoints.
- Input validation.
- Centralized error handling.

The project is designed with privacy and LGPD-oriented data protection principles in mind.

**Disclaimer:** ClinicOS is a project under development and has not been presented as a production-certified healthcare system. Do not use real patient or sensitive health information in the development environment.

---

## Documentation

The `Documents/` directory contains the project's technical and product documentation.

| Document | Description |
|---|---|
| [Product Vision](Documents/00-product-vision.md) | Product purpose, vision, audience, and objectives |
| [Business Model](Documents/01-business-model.md) | Business model and product positioning |
| [Personas](Documents/02-personas.md) | Target users and their needs |
| [User Journey](Documents/03-user-journey.md) | User experience and interaction flows |
| [Functional Requirements](Documents/04-functional-requirements.md) | Functional specifications |
| [Non-Functional Requirements](Documents/05-non-functional-requirements.md) | Quality and technical requirements |
| [Business Rules](Documents/06-business-rules.md) | Operational rules and constraints |
| [Use Cases](Documents/07-use-cases.md) | System use cases |
| [Flows](Documents/08-flows.md) | Process and workflow documentation |
| [System Architecture](Documents/09-architecture.md) | Architecture and technical organization |
| [Technology Stack](Documents/10-tech-stack.md) | Technologies and development tools |
| [Database Modeling](Documents/11-database-modeling.md) | Database entities and relationships |
| [API Documentation](Documents/12-api.md) | REST API endpoints and specifications |
| [Authentication](Documents/13-authentication.md) | Authentication mechanisms |
| [Permissions](Documents/14-permissions.md) | Roles and access control |
| [Design System](Documents/15-design-system.md) | Visual identity and interface standards |

---

## Roadmap

The following items represent planned development directions and are not necessarily implemented.

- [x] Backend architecture foundation
- [x] Authentication and JWT integration
- [x] Patient management API
- [x] Appointment management API
- [x] User management API
- [x] Dashboard API
- [x] Role-based access control
- [x] Clinic-level data isolation
- [x] Automated backend tests
- [ ] Frontend application
- [ ] Dashboard interface
- [ ] Financial management module
- [ ] Medical records module
- [ ] Notifications and automation
- [ ] Reports and analytics
- [ ] AI-powered administrative features
- [ ] Deployment and production infrastructure

---

## Author

**Laila de Araújo Mota**

Computer Science Student | Junior Software Developer

Interested in Backend Development, Full Stack Development, Software Engineering, and scalable applications.

- **GitHub:** [@Laila-dAM](https://github.com/Laila-dAM)
- **LinkedIn:** [Laila Mota](https://www.linkedin.com/in/laila-mota-674564314/)

---

<p align="center">
  Developed as an independent software engineering project.
</p>

<p align="center">
  <strong>ClinicOS — Simple. Fast. Intelligent. Secure.</strong>
</p>

<p align="center">
  ૮ ˙Ⱉ˙ ა bunxie.zip
</p>
