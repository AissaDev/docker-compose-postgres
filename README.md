# docker-compose-postgres

A small Spring Boot REST API sample demonstrating Spring Data JPA with a PostgreSQL database. The application defines an `Event` entity and repository, seeds three example events (Math, Info and Lab) when the repository is empty, and exposes them through `GET /events`.

## Technology

- Java 17
- Spring Boot 3.1.2
- Spring Web and Spring Data JPA
- PostgreSQL JDBC driver
- Spring Boot Docker Compose integration (optional runtime dependency)
- Maven

## API

| Method | Path | Description |
|---|---|---|
| GET | `/events` | Returns the persisted event list |

The application is configured to listen on port `8085`.

## Database prerequisite

The repository currently does not contain a `docker-compose.yml` or `compose.yaml` file. Provide a PostgreSQL instance and configure the datasource before running the application. The Docker Compose integration dependency alone does not provision a database without a compose file.

## Build and run

```bash
mvn test
mvn package
mvn spring-boot:run
```

Run the application only after PostgreSQL connectivity and datasource properties have been configured for your environment.
