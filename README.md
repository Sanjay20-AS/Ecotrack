# EcoTrack

EcoTrack is a waste-management platform that connects donors with collectors. Users can record and track waste, find nearby facilities, and access sustainability tools. The application also includes collector workflows and administration screens.

## Features

- Role-based donor, collector, and admin experiences
- Waste entry, pickup tracking, and collection scheduling
- Facility lookup, community, and marketplace screens
- Carbon-footprint tracking, rewards, and educational content
- User accounts, notifications, and settings

## Technology

- Frontend: React, TypeScript, and Vite
- Backend: Java 17, Spring Boot, and Spring Data JPA
- Database: PostgreSQL

## Prerequisites

- Node.js and npm
- Java 17
- PostgreSQL

## Run locally

### Backend

1. Create a PostgreSQL database named `ecotrack_db`, or update the datasource settings in `backend/src/main/resources/application.properties` to match your local database.
2. From the repository root, start the Spring Boot API:

   ```bash
   cd backend
   ./mvnw spring-boot:run
   ```

   On Windows, use:

   ```powershell
   cd backend
   .\mvnw.cmd spring-boot:run
   ```

   The API runs on `http://localhost:8080` by default, with endpoints under `/api`.

### Frontend

In another terminal, from the repository root:

```bash
npm install
npm run dev
```

Vite prints the local frontend URL when the development server starts. The frontend uses `http://localhost:8080` as its default API origin. To use a different backend, set `VITE_API_URL` in a local `.env.local` file (without the `/api` suffix), for example:

```dotenv
VITE_API_URL=http://localhost:8080
```

## Configuration and secrets

Configure database credentials, JWT signing secrets, and any optional third-party or mail credentials through your local backend configuration or deployment environment. Never commit real passwords, tokens, or API keys. For production, use a managed secrets store or environment variables and configure the frontend's `VITE_API_URL` for the deployed API.

## Build and tests

Build the frontend:

```bash
npm run build
```

Run backend tests:

```bash
cd backend
./mvnw test
```

On Windows, use `.\mvnw.cmd test`.

## Deployment and API documentation

- [Deployment guide](DEPLOYMENT.md)
- [Render deployment guide](RENDER_DEPLOYMENT.md)
- [API integration guide](API_INTEGRATION_GUIDE.md)
