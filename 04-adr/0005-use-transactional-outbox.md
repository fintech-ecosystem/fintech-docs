# ADR 0005 - Use Transactional Outbox

## Status

Accepted

## Context

Services need to update local state and publish events. If a database commit succeeds but event publishing fails, consumers may miss important financial changes.

## Decision

Use the transactional outbox pattern for critical domain events. A service writes business state and outbox records in the same database transaction, then publishes events asynchronously.

## Consequences

### Positive

* Prevents lost events after successful database commits.
* Makes event publishing retryable.
* Improves reliability for financial workflows.

### Negative

* Requires outbox tables and publisher workers.
* Consumers must still handle duplicate events.
* Event delivery is asynchronous.
