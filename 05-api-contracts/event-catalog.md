# Event Catalog

## Event Envelope

```json
{
  "eventId": "uuid",
  "eventType": "payment.succeeded.v1",
  "eventVersion": 1,
  "aggregateId": "payment-id",
  "occurredAt": "2026-01-01T00:00:00Z",
  "correlationId": "uuid",
  "payload": {}
}
```

## Events

| Event | Producer | Consumers |
|---|---|---|
| auth.user_registered.v1 | auth-service | user-service, notification-service, audit-service |
| kyc.submitted.v1 | kyc-service | notification-service, audit-service |
| kyc.approved.v1 | kyc-service | wallet-service, notification-service, audit-service |
| wallet.created.v1 | wallet-service | ledger-service, audit-service |
| wallet.transfer_completed.v1 | wallet-service | notification-service, audit-service, report-service |
| ledger.transaction_posted.v1 | ledger-service | wallet-service, report-service, audit-service |
| payment.succeeded.v1 | payment-service | settlement-service, notification-service, audit-service |
| payment.refunded.v1 | payment-service | ledger-service, settlement-service, audit-service |
| loan.disbursed.v1 | loan-service | ledger-service, notification-service, audit-service |
| settlement.completed.v1 | settlement-service | reconciliation-service, report-service, audit-service |

## Consumer Rules

* Consumers must be idempotent.
* Consumers must store processed event IDs when side effects are not naturally idempotent.
* Event schema changes require a new version.
