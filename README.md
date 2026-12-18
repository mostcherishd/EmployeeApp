# Employee Management System: Backend API and Jenkins CI/CD

Spring Boot REST API for managing employees, with a **Jenkins** pipeline that builds the app and publishes a Docker image, and a **Docker Compose** setup that runs the full stack (API, React frontend and MySQL).

Frontend repository: [mostcherishd/rtyhjkl](https://github.com/mostcherishd/rtyhjkl)

## Architecture

```
 Jenkins: mvn package ──► docker build ──► docker push (tag = Jenkins BUILD_ID)

 Docker Compose (network: jnetwork)
 ┌─────────────────┐    ┌──────────────────────┐    ┌──────────────┐
 │ frontend-ems    │──► │ backend-ems-api      │──► │ mysql_db     │
 │ React on Nginx  │    │ Spring Boot  :8082   │    │ MySQL :3306  │
 │ :3000 → 80      │    │ config from .env     │    │              │
 └─────────────────┘    └──────────────────────┘    └──────────────┘
```

## API endpoints

Base path: `/api/v1`. Swagger UI is enabled.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/employees` | Create an employee |
| GET | `/employees` | List all employees |
| GET | `/employees/{id}` | Get one employee |
| PUT | `/employees/{id}` | Update an employee |
| DELETE | `/employees/{id}` | Delete an employee |

## Jenkins pipeline

`Jenkinsfile` (declarative):

1. **build**: `mvn clean package` using the Jenkins-managed Maven tool.
2. **build image**: builds the Docker image, logs in to Docker Hub with Jenkins-stored credentials (`withCredentials`, password passed through `--password-stdin`) and pushes it, tagged with the Jenkins `BUILD_ID` so every build has a unique image.
3. **deploy**: placeholder stage for a future deployment step.

## Docker

- `Dockerfile`: runs the packaged JAR on `eclipse-temurin:17` and exposes port 8082.
- `docker-compose.yml`: runs MySQL, the API and the frontend on a user-defined bridge network, with `depends_on` start order, `restart: always` and database settings loaded from a `.env` file.

## Running locally

Copy `.example.env` to `.env` and set your own database password, then:

```bash
cp .example.env .env
./mvnw clean package -DskipTests
docker build -t customer-managment-system-api .
docker compose up -d
```

- API: http://localhost:8082/api/v1/employees
- Frontend: http://localhost:3000

## Configuration

Set in `.env` (see `.example.env`):

| Variable | Description |
|----------|-------------|
| `APP_PORT` | API port (8082) |
| `DATASOURCE_URL` | JDBC URL, for example `jdbc:mysql://mysql_db:3306/mysql_db` |
| `DATASOURCE_USERNAME` / `DATASOURCE_PASSWORD` | Database credentials |

## Tools

Java 17, Spring Boot, Maven, MySQL, Docker, Docker Compose, Jenkins, Docker Hub, Swagger
