# ADR 0001 — Use Polyrepo Architecture

## Status

Accepted

## Date

2026-06-18

## Context

The FinTech Core Platform contains multiple independent services:

```txt
fintech-api-gateway
fintech-auth-service
fintech-user-service
fintech-kyc-service
fintech-wallet-service
fintech-ledger-service
fintech-payment-service
fintech-risk-service
fintech-loan-service
fintech-settlement-service
fintech-reconciliation-service
fintech-notification-service
fintech-audit-service
fintech-report-service
```

Each service has a different business responsibility, database, deployment lifecycle, and set of dependencies.

The project initially considered a monorepo structure. However, the target learning goal is to simulate a real microservice organization where each service can be built, tested, versioned, and deployed independently.

## Decision

Use a polyrepo architecture.

Each service will have its own repository.

Shared repositories:

```txt
fintech-contracts
fintech-common-java
fintech-local-dev
fintech-infra
fintech-docs
```

Business service repositories:

```txt
fintech-api-gateway
fintech-auth-service
fintech-user-service
fintech-kyc-service
fintech-wallet-service
fintech-ledger-service
fintech-payment-service
fintech-risk-service
fintech-loan-service
fintech-settlement-service
fintech-reconciliation-service
fintech-notification-service
fintech-audit-service
fintech-report-service
```

## Rationale

Polyrepo is chosen because it provides:

1. Clear service ownership.
2. Independent build pipeline.
3. Independent deployment lifecycle.
4. Better simulation of real microservice team structure.
5. Clearer service boundary.
6. Easier demonstration of production-style system organization.
7. Lower risk of accidentally importing internal implementation from another service.

## Consequences

### Positive Consequences

* Each service can evolve independently.
* Each service can have its own CI/CD pipeline.
* Each service can control its dependencies.
* Service boundary becomes more explicit.
* It is easier to explain ownership during interviews.
* It better reflects how many real-world microservice organizations operate.

### Negative Consequences

* More repositories to manage.
* Local development becomes more complex.
* Shared contracts must be versioned carefully.
* Shared common library updates require dependency upgrades.
* Cross-service refactoring is slower than in monorepo.
* More CI/CD setup work is needed.

## Alternatives Considered

### Alternative 1 — Monorepo

All services live in one repository.

Pros:

* Easier local development.
* Easier global search and refactor.
* Easier dependency alignment.
* Simpler initial setup.

Cons:

* Weaker service ownership.
* Easier to accidentally couple services.
* Harder to simulate real independent deployment.
* Can hide bad boundaries.

Rejected because this project aims to practice service independence and portfolio-level microservice architecture.

### Alternative 2 — Modular Monolith

Build all modules inside one Spring Boot application.

Pros:

* Much simpler.
* Faster to build.
* Easier debugging.
* Lower infrastructure overhead.

Cons:

* Does not practice distributed system concerns.
* Does not demonstrate microservice deployment.
* Does not force service boundary discipline.
* Does not practice event-driven integration.

Rejected because the project goal is to learn microservice architecture in a FinTech context.

## Implementation Rules

1. Each service must have its own Git repository.
2. Each service must have its own `README.md`.
3. Each service must have its own `Dockerfile`.
4. Each service must have its own database migration folder.
5. Each service must have its own CI pipeline.
6. Services must not import implementation code from other service repositories.
7. Shared technical utilities must live in `fintech-common-java`.
8. API and event contracts must live in `fintech-contracts`.
9. Local orchestration must live in `fintech-local-dev`.
10. Architecture and requirement documents must live in `fintech-docs`.

## Repository Layout

```txt
your-org/
├── fintech-contracts
├── fintech-common-java
├── fintech-local-dev
├── fintech-infra
├── fintech-docs
│
├── fintech-api-gateway
├── fintech-auth-service
├── fintech-user-service
├── fintech-kyc-service
├── fintech-wallet-service
├── fintech-ledger-service
├── fintech-payment-service
├── fintech-risk-service
├── fintech-loan-service
├── fintech-settlement-service
├── fintech-reconciliation-service
├── fintech-notification-service
├── fintech-audit-service
└── fintech-report-service
```

## Validation

This decision is valid if:

```txt
[ ] Each service can build independently.
[ ] Each service can run independently with its own configuration.
[ ] Each service owns its own database migration.
[ ] No service imports another service's internal code.
[ ] Shared contracts are imported through versioned dependencies or copied generated artifacts.
[ ] Local environment can start multiple services through fintech-local-dev.
```
