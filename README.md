# Journal App

A personal journaling backend built with Java and Spring Boot. The application provides REST APIs for managing journal entries, authenticating users, and retrieving weather information through an external API with Redis caching.

## Features

- Create, retrieve, update and delete personal journal entries.
- User authentication using Spring Security and stateless HTTP Basic authentication.
- BCrypt password hashing and administrator authorization.
- User-specific access to journal entries.
- MongoDB persistence for application data.
- External weather API integration with Redis caching and a five-minute time-to-live (TTL).
- Database-backed application configuration.

## Technology Stack

| Component | Technology |
| --- | --- |
| Language | Java |
| Backend | Spring Boot, Spring MVC |
| Security | Spring Security, HTTP Basic, BCrypt |
| Database | MongoDB |
| Cache | Redis |
| Build tool | Maven |
| API style | REST |

## Architecture

The application follows a layered backend approach, separating HTTP request handling, business logic and data access.

```mermaid
flowchart TD
    Client[API client] --> Security[Spring Security]
    Security --> Controller[REST controllers]
    Controller --> Service[Service layer]
    Service --> Repository[Repository layer]
    Repository --> MongoDB[(MongoDB)]
    Service --> Cache[(Redis)]
    Service --> Weather[External weather API]
```

## Getting Started

### Prerequisites

- JDK compatible with the version specified in `pom.xml`
- Maven
- MongoDB instance
- Redis instance
- Credentials for the configured weather API

### Local setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Anas-en/journal-App.git
   cd journal-App
   ```

2. Start MongoDB and Redis, or prepare accessible remote instances.
3. Configure the database connection, Redis connection and weather API credentials using the application's configuration. Check the configuration under `src/main/resources` and any database-backed settings used by the application.
4. Build and start the application:

   ```bash
   mvn clean package
   mvn spring-boot:run
   ```

   On Windows, the same commands can be run in PowerShell with Maven installed.

## API Usage

Use an HTTP client such as Postman to interact with the REST endpoints. Consult the controller mappings in the source code for the exact routes, methods and request bodies.

| API area | Purpose |
| --- | --- |
| User management | Manage user accounts |
| Journal management | Create, view, update and delete journal entries |
| Administration | Perform administrator-authorized operations |
| Weather integration | Retrieve weather information through the backend |

For protected requests, select **Basic Auth** in your HTTP client and provide a valid username and password. Use HTTPS when deploying the application outside a local development environment.

## Engineering Concepts

This project explores practical backend development concepts, including REST API design, authentication and authorization, password hashing, NoSQL data modelling, separation of concerns, external API integration, and time-based cache expiration.

## Security and Configuration

Keep database credentials, API keys and other secrets outside version control. Use environment variables or an untracked local configuration where supported. Do not commit real credentials in application configuration files.

## Author

Mohd Anas — [GitHub](https://github.com/Anas-en)
