# ADR 0002 - Use Java and Spring Boot

## Status

Accepted

## Context

The project initially considered Golang. The technology stack has been changed to Java and Spring Boot to align with banking and enterprise backend development.

## Decision

Use Java 21 and Spring Boot 3.x for all backend microservices.

## Consequences

### Positive

* Strong ecosystem for enterprise and banking systems.
* Good support for security, data access, messaging, validation, and observability.
* Easier to demonstrate Java backend experience to financial companies.

### Negative

* Higher memory usage compared to Go.
* More framework complexity.
* Requires careful package and dependency management.
