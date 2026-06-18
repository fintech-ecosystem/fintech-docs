
---

# ADR 0002 — Use Java and Spring Boot

## Status

Accepted

## Date

2026-06-18

## Context

The project was originally planned with Golang. The technology stack has been changed to Java and Spring Boot.

The domain remains the same:

```txt
wallet
ledger
payment
risk
loan
settlement
reconciliation
audit
reporting
```

The target career direction includes backend engineering roles in FinTech, banking, and enterprise systems. Java and Spring Boot are widely used in these environments because of their mature ecosystem for security, web APIs, data access, messaging, observability, and enterprise integration.

## Decision

Use Java 21 and Spring Boot 3.x as the main backend stack for all services.

Recommended stack:

```txt
Java 21
Spring Boot 3.x
Spring Web
Spring Security
Spring Cloud Gateway
Spring Data JPA
Spring Data Redis
Spring Kafka
Spring Validation
Spring Boot Actuator
PostgreSQL
Redis
Kafka
Flyway
Docker Compose
Micrometer
OpenTelemetry
Resilience4j
Testcontainers
JUnit 5
Mockito
```

## Rationale

Java and Spring Boot are chosen because:

1. They are common in banking and enterprise backend systems.
2. Spring Boot provides fast service bootstrapping.
3. Spring Security is strong for authentication and authorization.
4. Spring Data JPA simplifies persistence.
5. Spring Kafka supports event-driven integration.
6. Spring Cloud Gateway is suitable for API Gateway.
7. Spring Boot Actuator and Micrometer help with observability.
8. Testcontainers works well for integration tests.
9. Java has strong typing and mature tooling.
10. The stack is attractive for FinTech/backend job applications.

## Consequences

### Positive Consequences

* Strong ecosystem for microservices.
* Mature libraries for security, persistence, messaging, testing, and monitoring.
* Easier to align with many banking technology stacks.
* Clear dependency injection model.
* Good support for layered architecture.
* Rich documentation and community support.
* Good compatibility with Docker and Kubernetes.

### Negative Consequences

* Higher memory usage compared to Go.
* More framework abstraction.
* Risk of overusing annotations without understanding business logic.
* Startup time can be slower than Go.
* Dependency management can become heavy.
* Requires discipline to keep domain logic clean and not framework-dependent.

## Alternatives Considered

### Alternative 1 — Golang

Pros:

* Lightweight runtime.
* Fast startup.
* Good concurrency model.
* Simple deployment binary.
* Good for high-performance services.

Cons:

* Less aligned with many traditional banking stacks.
* More manual implementation for enterprise patterns.
* Smaller ecosystem for certain enterprise integrations compared to Spring.

Rejected because the user's current learning direction has moved to Java/Spring Boot.

### Alternative 2 — Node.js

Pros:

* Fast development.
* Large ecosystem.
* Good for API services.

Cons:

* Less ideal for demonstrating enterprise banking backend patterns.
* Runtime type safety depends on TypeScript discipline.
* Not the main target stack for this project.

Rejected because Java/Spring Boot is more aligned with target jobs.

### Alternative 3 — .NET

Pros:

* Strong enterprise ecosystem.
* Good performance.
* Strong tooling.

Cons:

* Not the selected learning target.
* Less relevant if the user wants to focus on Java backend roles.

Rejected because the project focuses on Java/Spring Boot.

## Implementation Rules

1. Use Java 21.
2. Use Spring Boot 3.x.
3. Use Maven or Gradle consistently across all services.
4. Use package-by-feature or clean layered package structure.
5. Keep domain logic independent from framework-specific code where practical.
6. Use DTOs for API input/output.
7. Do not expose JPA entities directly from controllers.
8. Use Flyway for database migrations.
9. Use Testcontainers for integration tests.
10. Use Actuator for health checks.
11. Use Micrometer/OpenTelemetry for metrics and tracing.
12. Use Resilience4j for retry, timeout, and circuit breaker where needed.

## Standard Service Structure

Each service should follow this structure:

```txt
service-repo/
├── src/main/java/com/yourorg/fintech/{service}/
│   ├── application/
│   ├── domain/
│   ├── infrastructure/
│   ├── interfaces/
│   └── bootstrap/
│
├── src/main/resources/
│   ├── application.yml
│   └── db/migration/
│
├── src/test/java/
├── Dockerfile
├── README.md
├── pom.xml or build.gradle
└── .env.example
```

Recommended package meaning:

```txt
domain
→ business entities, value objects, domain rules, domain events

application
→ use cases, commands, queries, application services

infrastructure
→ database, Kafka, Redis, external clients

interfaces
→ REST controllers, request/response DTOs, API mappers

bootstrap
→ configuration, dependency wiring, app startup
```

## Validation

This decision is valid if:

```txt
[ ] Each service can start as a Spring Boot application.
[ ] Each service exposes Actuator health endpoint.
[ ] Each service uses Java 21.
[ ] Each service uses consistent build tool.
[ ] Domain logic is not placed directly inside controllers.
[ ] Database schema changes are managed by Flyway.
[ ] Integration tests can run with Testcontainers.
```
