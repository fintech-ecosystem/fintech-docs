# ADR 0003 — Use Database Per Service

## Status

Accepted

## Date

2026-06-18

## Context

The platform is designed as a microservice system. Each service owns a specific business capability.

If services share the same database tables, they become tightly coupled. A schema change in one service can break another service. This creates a distributed monolith instead of real microservices.

In a financial system, data ownership is especially important because different services own different business truths.

Examples:

```txt
ledger-service owns ledger postings
payment-service owns payment lifecycle
loan-service owns loan lifecycle
wallet-service owns wallet status
kyc-service owns KYC review state
```

## Decision

Use database-per-service.

Each service owns its own database or schema.

In local development, services may share the same PostgreSQL server but must use separate databases or schemas.

Recommended local setup:

```txt
auth_db
user_db
kyc_db
wallet_db
ledger_db
payment_db
risk_db
loan_db
settlement_db
reconciliation_db
notification_db
audit_db
report_db
```

## Rationale

Database-per-service is chosen because it provides:

1. Clear data ownership.
2. Better service autonomy.
3. Independent schema evolution.
4. Reduced coupling.
5. Better alignment with microservice boundaries.
6. Easier explanation of service responsibility.
7. Safer financial data ownership.

## Consequences

### Positive Consequences

* Each service can evolve its schema independently.
* Data ownership is explicit.
* Services are less coupled.
* Team/service boundary is clearer.
* The system better reflects real microservice architecture.
* It reduces accidental cross-domain data mutation.

### Negative Consequences

* Cross-service queries become harder.
* Reporting becomes more complex.
* Local development requires more database setup.
* Transactions across services are harder.
* Requires eventual consistency.
* Requires API calls, events, or projections to access data from other services.

## Alternatives Considered

### Alternative 1 — Shared Database

All services use the same database and can query each other’s tables.

Pros:

* Easier joins.
* Easier reporting.
* Faster initial development.
* Simpler local setup.

Cons:

* Strong coupling.
* Schema changes can break multiple services.
* Service ownership becomes unclear.
* Business rules can be bypassed.
* Not a good microservice practice.
* Dangerous for financial systems.

Rejected because it breaks service boundaries.

### Alternative 2 — Shared Database With Separate Schemas

All services use the same PostgreSQL instance but each service has its own schema.

Pros:

* Easier local setup.
* Some ownership separation.
* Lower infrastructure overhead.

Cons:

* Still possible to query across schemas.
* Requires discipline.
* Not fully isolated.

Accepted only for local development if each service still treats its schema as private.

### Alternative 3 — One Physical Database Per Service

Each service uses a separate database instance.

Pros:

* Strong isolation.
* Best service autonomy.
* Strong production-like boundary.

Cons:

* More operational overhead.
* More complex local environment.
* More resource usage.

Can be used later for production simulation, but for local learning, separate databases/schemas in one PostgreSQL server are acceptable.

## Implementation Rules

1. Each service must own its own database or schema.
2. Each service must keep migrations inside its own repository.
3. Services must not directly query another service’s database.
4. Services must not directly update another service’s database.
5. Cross-service data access must happen through API or events.
6. Reporting service must build read models through events or service APIs.
7. Reconciliation service can call payment/ledger APIs or consume projections.
8. No cross-service foreign key constraints.
9. No cross-service database joins.
10. Data correction must happen through owning service APIs.

## Database Ownership Matrix

| Service                        | Database          |
| ------------------------------ | ----------------- |
| fintech-auth-service           | auth_db           |
| fintech-user-service           | user_db           |
| fintech-kyc-service            | kyc_db            |
| fintech-wallet-service         | wallet_db         |
| fintech-ledger-service         | ledger_db         |
| fintech-payment-service        | payment_db        |
| fintech-risk-service           | risk_db           |
| fintech-loan-service           | loan_db           |
| fintech-settlement-service     | settlement_db     |
| fintech-reconciliation-service | reconciliation_db |
| fintech-notification-service   | notification_db   |
| fintech-audit-service          | audit_db          |
| fintech-report-service         | report_db         |

## Examples

### Correct

```txt
payment-service needs to post money movement
→ calls ledger-service API
→ ledger-service writes ledger_db
```

```txt
report-service needs payment summary
→ consumes payment.succeeded.v1
→ updates local report_db
```

```txt
reconciliation-service needs payment records
→ calls payment-service API
or
→ reads local projection from payment events
```

### Incorrect

```txt
payment-service inserts directly into ledger_db.postings
```

```txt
wallet-service updates ledger_db.journal_entries
```

```txt
report-service joins payment_db.payments with ledger_db.postings
```

## Cross-Service Consistency

The platform should not use distributed database transactions across multiple services.

Instead, use:

```txt
local transaction
transactional outbox
domain events
idempotent consumers
retry
compensation when needed
```

Example:

```txt
payment-service updates payment status
payment-service stores outbox event in same DB transaction
outbox worker publishes payment.succeeded.v1
settlement-service consumes event
report-service consumes event
audit-service consumes event
```

## Validation

This decision is valid if:

```txt
[ ] Each service has its own migration directory.
[ ] No service repository contains SQL migration for another service.
[ ] No service uses another service’s DB credentials.
[ ] No code performs cross-service SQL joins.
[ ] Cross-service data dependency is handled through API or event.
[ ] Report and audit services maintain their own read models.
```
