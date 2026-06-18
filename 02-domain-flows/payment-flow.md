# Payment Flow

## Goal

Customer can initiate a payment, and the payment is risk checked, routed, executed, and posted to ledger.

## Flow

```txt
Initiate payment
-> Validate idempotency key
-> Evaluate risk
-> Route payment
-> Execute provider call
-> Handle result
-> Post ledger transaction
-> Publish payment event
```

## Payment States

```txt
INITIATED
-> RISK_CHECKING
-> RISK_APPROVED
-> PROCESSING
-> SUCCEEDED
-> FAILED
-> REFUNDED
```

## Services Involved

* payment-service
* risk-service
* ledger-service
* settlement-service
* notification-service
* audit-service

## Business Rules

* Payment initiation must be idempotent.
* A risky payment can be rejected or sent to manual review.
* Ledger posting happens only after final successful payment result.
* Refund must create a reversal or compensating ledger entry.
