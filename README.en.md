# user-service

Students and employees microservice of FitCore, an academic gym management system built by a team.

[Português](README.md)

## Problem

Other parts of the system, such as finance and analytics, need to know about student and employee registrations and changes. This service owns that data and publishes events to RabbitMQ instead of calling the other services directly.

## Running

With Docker Compose, from the [infra](https://github.com/juander/infra) repository, cloned next to this one in a folder named `user-service`. Compose reads an `.env` file, which is not versioned.

```bash
docker compose --profile core up --build user-service
```

Without Docker: JDK 17 and running instances of PostgreSQL (database `auth`), RabbitMQ and MinIO. Development defaults and variables (`DB_*`, `RABBITMQ_*`, `MINIO_*`) are in [application.yml](src/main/resources/application.yml).

```bash
sh gradlew bootRun
sh gradlew test   # loads the application context; requires the same services
```

- API at `http://localhost:8081`, routes `/api/students` and `/api/employees`
- Swagger UI at `/swagger-ui.html`; health and metrics at `/actuator/health` and `/actuator/prometheus`
- Fake data on startup: `USER_SEEDING_ENABLED=true`

## Technical decisions

- Domain and use cases are separated from web, persistence and messaging through ports and adapters. Domain classes do not depend on Spring or JPA.
- Registrations, deletions and changes of plan, role and status produce events.
- Employees are created inactive. Activation comes from the finance service through the `user-employee-status-changed-queue` queue.
- Profile pictures are stored in MinIO; the database keeps the object key.

## Known limitations

- The service has no authentication of its own.
- There are no retries or dead-letter queue. If publishing a registration fails, the error is logged and the record stays saved.
- The only automated test checks that the application starts.

## Stack

Kotlin 1.9, Java 17, Spring Boot 3.5 (Web, Data JPA, AMQP, Actuator), PostgreSQL, RabbitMQ, MinIO, Gradle, Docker.

## Authorship

Academic team project (FitCore, 2025). The code of this service was written by Juan Henrique Aguiar Paes, author of every commit in the repository.
