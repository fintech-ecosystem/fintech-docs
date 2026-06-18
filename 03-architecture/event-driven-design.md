# Event-Driven Design

## Purpose

Events allow services to react to business changes without direct runtime coupling.

## Event Rules

* Events describe facts that already happened.
* Event names use past tense.
* Events are versioned with suffixes such as `.v1`.
* Every event includes `eventId`, `eventType`, `eventVersion`, `occurredAt`, `aggregateId`, and `correlationId`.
* Financial state events are published through a transactional outbox.

## Example Events

| Event | Producer | Consumers |
|---|---|---|
| user.registered.v1 | user-service | notification-service, audit-service |
| kyc.approved.v1 | kyc-service | wallet-service, notification-service, audit-service |
| wallet.created.v1 | wallet-service | ledger-service, audit-service |
| ledger.transaction_posted.v1 | ledger-service | wallet-service, report-service, audit-service |
| payment.succeeded.v1 | payment-service | settlement-service, notification-service, audit-service |
| loan.disbursed.v1 | loan-service | ledger-service, notification-service, audit-service |
| settlement.completed.v1 | settlement-service | reconciliation-service, report-service, audit-service |

## Outbox Flow

```txt
Business transaction
-> write domain state
-> write outbox event in same DB transaction
-> outbox publisher reads unsent events
-> publish to Kafka
-> mark event as sent
```
