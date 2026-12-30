# Bandit Games Platform Backend

A modular Spring Boot API for managing players, games, lobbies and notifications in the Bandit Games platform.

## Overview

The backend exposes REST endpoints for player profiles and friendships, game catalog management, lobby coordination and user notifications. It integrates with Keycloak for JWT-based authentication.

## Technology stack

- Java 21 and Spring Boot 3.5.7
- Spring Modulith and Spring Data JPA
- PostgreSQL for persistence
- Spring Security OAuth2 Resource Server and Keycloak
- RabbitMQ and Spring AMQP
- Gradle and Docker Compose

## Key features

- Player profiles, friend requests and friendships
- Game registration, catalog management and achievements
- Lobby creation, invitations, readiness and game start coordination
- User notifications and notification actions
- JWT authentication and role conversion for Keycloak realm roles

## Architecture

The source is organized by functional module. Players, games, lobbies and notifications contain domain code and adapters. Ports define boundaries between domain behavior and external integrations. Shared configuration and events live in the common module.

The implementation publishes Spring application events for domain changes. The repository also includes messaging adapters and RabbitMQ infrastructure.

## Local setup

Run the following commands from the repository root unless a directory change is shown.

### Prerequisites

- JDK 21
- Docker with Docker Compose
- A local Keycloak realm configured for the application

### Start infrastructure

The Compose configuration is under `infrastructure/`. To start the database, message broker and identity provider services for local development:

```bash
cd infrastructure
docker compose up -d app_postgres app_rabbitmq idp_mysql idp_keycloak
cd ..
```

Check service status with `docker compose -f infrastructure/compose.yaml ps`.

### Configure authentication

The default resource server configuration expects the `banditgames` realm at `http://localhost:8180`. Create or configure that realm in the Keycloak administration console and configure users and roles as needed for authenticated requests. Keep credentials and client secrets outside version control.

Review `src/main/resources/application.properties` for the local database, broker and issuer settings. Ensure they match your environment before starting the application.

## Run the application

```bash
./gradlew bootRun
```

The application properties set the local server port to 8081. The Compose backend service also maps host port 8081 to container port 8080. Check runtime overrides if using a different configuration.

## Testing

```bash
./gradlew test
```

Some integration tests may require Docker for Testcontainers. HTTP request examples are in `src/test/http/`, including player, game, lobby and notification requests. Configure your local HTTP client environment for authenticated requests.

## API overview

| Resource | Base path |
| --- | --- |
| Players | `/api/players` |
| Games | `/api/games` |
| Lobbies | `/api/lobbies` |
| Notifications | `/api/notifications` |

## Project structure

```text
src/main/java/com/banditgames/platform/
  players/        Player and friendship features
  games/          Game catalog and achievements
  lobby/          Lobby coordination
  notifications/  Notification handling
  common/         Shared configuration and events
src/main/resources/  Application configuration
src/test/http/      HTTP request examples
infrastructure/     Docker Compose service definitions
```
