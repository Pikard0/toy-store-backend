# Toy Store Backend

Multi-module Spring Boot backend for a toy store. The repository is organised as a small service-oriented system and includes authentication, catalogues, orders and document/report generation.

## Modules

- `catalog-service` — product catalogue and related endpoints;
- `order-service` — order workflow, security and reporting;
- `common` — shared models and utilities;
- `keycloak` — local identity-provider configuration;
- `compose.yaml` — local infrastructure for development.

## Stack

Java, Spring Boot, Maven, MariaDB, RabbitMQ, Keycloak, Docker Compose, FreeMarker and OpenHTMLToPDF.

## Run locally

```bash
docker compose up -d
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` instead of `./mvnw`. Read the configuration files before starting the stack and override local passwords through environment variables; the values in `compose.yaml` are development defaults only.

## Documentation

The `docs` directory contains the lab-specific design and API notes. This is an educational backend, but the module boundaries and testing setup are intended to mirror real service development.
