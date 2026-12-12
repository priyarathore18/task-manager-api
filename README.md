# Task Manager API

A small REST API for managing tasks, built with **Java 17, Spring Boot 3 and PostgreSQL**.

## Features
- CRUD endpoints for tasks
- Request validation with clear JSON error responses
- Pagination and filtering by status
- Consistent error format (RFC 7807 problem details)
- Integration tests with MockMvc
- Docker and docker-compose setup

## Run it
```bash
docker compose up --build
```
The API is then available at `http://localhost:8080`.

Or run locally with your own PostgreSQL (`DB_URL`, `DB_USER`, `DB_PASSWORD` environment variables):
```bash
mvn spring-boot:run
```

## Endpoints
| Method | Path | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks?status=TODO&page=0&size=10` | List tasks (paginated, optional status filter) |
| GET | `/api/tasks/{id}` | Get one task |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task |

Example:
```bash
curl -X POST http://localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Write README","description":"Document the API"}'
```

## Tests
```bash
mvn test
```

## Project structure
`controller` → `service` → `repository`, with `dto` for requests, `exception` for error handling.
