# Payment Service Contract Notes

## Purpose

Payment service owns payment lifecycle, routing, provider interaction simulation, retry, failure handling, and refund.

## Main APIs

| Method | Path | Purpose |
|---|---|---|
| POST | `/payments` | Initiate payment |
| GET | `/payments/{paymentId}` | Get payment detail |
| POST | `/payments/{paymentId}/retry` | Retry failed or timed-out payment |
| POST | `/payments/{paymentId}/refunds` | Refund a successful payment |
| GET | `/payments` | Search payments |

## Main Events

* payment.initiated.v1
* payment.risk_approved.v1
* payment.succeeded.v1
* payment.failed.v1
* payment.refunded.v1

## Notes

* Payment initiation must be idempotent.
* Payment success triggers ledger posting.
* Refund creates a compensating flow.
* Risk decision is required before execution.
