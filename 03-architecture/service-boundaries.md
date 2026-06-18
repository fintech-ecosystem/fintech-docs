# Service Boundaries

## Principle

Each service owns one business capability and its own database. Other services must not read or write its database directly.

## Boundaries

| Service | Owns | Must Not Own |
|---|---|---|
| auth-service | Credentials, tokens, roles | Customer business profile |
| user-service | Customer profile | KYC decision |
| kyc-service | KYC profile and review state | Wallet creation logic |
| wallet-service | Wallet identity and wallet state | Ledger source-of-truth balance |
| ledger-service | Accounts, journal entries, postings | Payment routing |
| payment-service | Payment lifecycle | Ledger accounting rules |
| risk-service | Risk rules and decisions | Payment execution |
| loan-service | Loan lifecycle and repayment schedule | Generic payment processing |
| settlement-service | Settlement batches | Payment authorization |
| reconciliation-service | Statement imports and match results | Ledger posting |
| notification-service | Notification templates and delivery logs | Business decisions |
| audit-service | Audit event records | Business state mutation |
| report-service | Read models and summaries | Source-of-truth financial state |

## Cross-Service Rules

* Prefer events for state propagation.
* Use synchronous calls only when the caller needs an immediate decision.
* Include idempotency keys for retried financial commands.
* Include correlation IDs in HTTP headers and event metadata.
