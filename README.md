# HRGenius

HRGenius is a human resources management system with an Angular frontend and a Spring Boot REST API. It supports employee and department management, attendance, leave requests, payroll, onboarding, recruitment, and performance workflows.

## Technology stack

- **Frontend:** Angular 22, TypeScript, Angular Material
- **Backend:** Java 17, Spring Boot 3, Spring Security, Spring Data JPA
- **Database:** MySQL by default; an H2 in-memory profile is available for local development
- **Authentication:** JWT and optional Google sign-in

## Repository layout

```text
frontend/   Angular web application
backend/    Spring Boot API and Maven Wrapper
```

## Prerequisites

- Node.js and npm
- JDK 17 or newer
- MySQL 8 or newer for the default backend configuration, or use the H2 profile

## Run locally

### 1. Configure and start the backend

Create your local backend environment file from the example:

```powershell
Copy-Item backend\.env.example backend\.env
```

Spring Boot does not load `.env` files by itself. Set the values from `backend\.env.example` in your shell, IDE run configuration, or deployment environment. At minimum, configure `DB_USER` and `DB_PASSWORD` for MySQL, and make sure the `hrgenius` database exists. You can optionally set `DB_URL` instead of the `DB_HOST`, `DB_PORT`, and `DB_NAME` connection components.

Start the API from the repository root:

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

To run without MySQL, use the H2 profile:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=h2"
```

The API listens on `http://localhost:8080`. OpenAPI documentation is available at `http://localhost:8080/swagger-ui.html`.

### 2. Configure and start the frontend

In another terminal, create the frontend environment file and install dependencies:

```powershell
Copy-Item frontend\.env.example frontend\.env
cd frontend
npm install
npm start
```

The frontend runs at `http://localhost:4200`. `BACKEND_API` in `frontend\.env` is the backend base URL; the frontend setup script appends `/api` when needed. Set `GOOGLE_CLIENT_ID` if you want to enable Google sign-in.

## Environment variables

- [Frontend environment example](frontend/.env.example): backend URL and Google OAuth client ID.
- [Backend environment example](backend/.env.example): server, database, JWT, CORS, mail, and Google OAuth settings.

Do not commit real credentials or secrets. Replace the example JWT secret with a private, randomly generated secret outside local development.

## Build and test

Frontend:

```powershell
cd frontend
npm run build
npm test
```

Backend:

```powershell
cd backend
.\mvnw.cmd test
```
