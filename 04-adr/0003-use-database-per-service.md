# ADR 0003 - Use Database Per Service

## Status

Accepted

## Context

Microservices need clear ownership boundaries. Shared databases make services tightly coupled and make independent evolution difficult.

## Decision

Each service owns its own database or schema. Other services communicate through APIs and events.

## Consequences

### Positive

* Clear data ownership.
* Independent migrations.
* Reduced accidental coupling.
* Better service autonomy.

### Negative

* Cross-service queries become harder.
* Reporting requires read models or data replication.
* Eventual consistency must be handled explicitly.
