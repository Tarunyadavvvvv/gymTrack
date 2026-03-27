# GymTrack MVP

A simple, mobile-first web application for gym owners to track members, payments, and renewals.

## Tech Stack

- Backend: Java 17 + Spring Boot 3.2
- Frontend: React 18
- Database: PostgreSQL 15
- Auth: JWT

## Quick Start

### Option A: Docker

1. Start PostgreSQL and the backend:

```bash
docker compose up --build -d
```

The backend is published on `http://localhost:8081` by default to avoid clashes with other apps already using port `8080`. If you want a different host port, set `BACKEND_HOST_PORT` before starting Docker.

2. Start the frontend:

```bash
cd frontend
npm install
npm start
```

3. Open the app at `http://localhost:3000`.

The PostgreSQL database runs in Docker and stores data in the named volume `gymtrack_data`, so your data survives container restarts.

### Option B: Manual Backend Run

If you want to run the backend outside Docker, you can still do that. The datasource settings now support environment variables:

```properties
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:postgresql://localhost:5432/gymdb}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:postgres}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:postgres}
```

Start only the database with:

```bash
docker compose up -d postgres
```

Then run the backend from the `backend` folder with Maven.

## Notes

- `docker-compose.yml` starts both `postgres` and `backend`.
- `schema.sql` initializes the database schema on the first database startup.
- Spring JPA still uses `ddl-auto=update`, so small schema updates continue to be applied automatically.
