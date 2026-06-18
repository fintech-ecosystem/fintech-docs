# Service Boundaries — FinTech Core Platform

## 1. Purpose

This document defines the service boundaries of the FinTech Core Platform.

The goal is to make sure each microservice has a clear business responsibility, owns its own data, and communicates with other services only through APIs or events.

This document helps prevent common microservice mistakes such as:

* One service directly querying another service's database.
* Sharing business domain models through common libraries.
* Duplicating ownership of the same business concept.
* Turning microservices into a distributed monolith.
* Putting all business logic into API Gateway.
* Treating wallet balance as a mutable column instead of deriving it from ledger postings.

---

## 2. Boundary Principles

## 2.1 One Service Owns One Business Capability

Each service must own a clear business capability.

Example:

```txt
fintech-ledger-service
→ owns double-entry accounting and ledger postings

fintech-payment-service
→ owns payment lifecycle and payment routing

fintech-loan-service
→ owns loan lifecycle and repayment schedule
```

A service should not exist only because of a technical layer. It should exist because it owns a business responsibility.

---

## 2.2 One Service Owns One Database

Each service owns its own database or schema.

Correct:

```txt
fintech-payment-service → payment_db
fintech-ledger-service  → ledger_db
fintech-loan-service    → loan_db
```

Incorrect:

```txt
payment-service directly queries ledger_db
loan-service directly updates payment_db
wallet-service directly writes ledger_db
```

A service can only access another service’s data through:

```txt
1. Synchronous API call
2. Asynchronous domain event
3. Read model built from consumed events
```

---

## 2.3 No Shared Business Domain Model

Business domain objects must not be shared through `fintech-common-java`.

Incorrect:

```txt
fintech-common-java/domain/Wallet.java
fintech-common-java/domain/Loan.java
fintech-common-java/domain/Payment.java
```

Correct:

```txt
Wallet.java  → fintech-wallet-service
Loan.java    → fintech-loan-service
Payment.java → fintech-payment-service
```

`fintech-common-java` should only contain technical utilities such as:

```txt
common error format
correlation ID
logging
security helpers
Kafka message wrapper
outbox base classes
idempotency helper
money value object if generic enough
```

---

## 2.4 API Gateway Does Not Own Business Logic

The API Gateway is responsible for:

```txt
routing
authentication check
rate limiting
correlation ID propagation
request logging
basic security filters
```

The API Gateway is not responsible for:

```txt
checking wallet balance
posting ledger transactions
approving KYC
calculating risk score
generating repayment schedule
running reconciliation
```

Business logic must live in the owning service.

---

## 2.5 Ledger Is the Financial Source of Truth

The system must not treat wallet balance as a mutable field.

Incorrect:

```sql
UPDATE wallets
SET balance = balance - 100000
WHERE id = 'wallet-a';
```

Correct:

```txt
wallet-service requests ledger-service to post a balanced journal entry.
ledger-service stores debit and credit postings.
balance is calculated from postings.
```

The ledger service owns:

```txt
ledger accounts
journal entries
postings
financial transactions
reversal entries
account statements
balance calculation
```

---

## 2.6 Use Synchronous Calls for Decisions

Use synchronous API calls when the caller needs an immediate decision.

Examples:

```txt
payment-service → risk-service
payment-service → ledger-service
wallet-service  → ledger-service
loan-service    → risk-service
loan-service    → payment-service
```

---

## 2.7 Use Events for Notifications and Projections

Use events when other services need to react asynchronously.

Examples:

```txt
kyc.approved.v1
→ wallet-service creates wallet
→ notification-service sends message
→ audit-service stores audit log

payment.succeeded.v1
→ settlement-service includes payment in batch
→ notification-service sends receipt
→ report-service updates payment report
→ audit-service stores audit log
```

---

## 3. System Service Map

```txt
fintech-api-gateway
        |
        v
+---------------------+
| Business Services   |
+---------------------+
        |
        +--> fintech-auth-service
        +--> fintech-user-service
        +--> fintech-kyc-service
        +--> fintech-wallet-service
        +--> fintech-ledger-service
        +--> fintech-payment-service
        +--> fintech-risk-service
        +--> fintech-loan-service
        +--> fintech-settlement-service
        +--> fintech-reconciliation-service
        +--> fintech-notification-service
        +--> fintech-audit-service
        +--> fintech-report-service
```

---

## 4. Service Ownership Matrix

| Service                        | Owns                                                         | Does Not Own                                      |
| ------------------------------ | ------------------------------------------------------------ | ------------------------------------------------- |
| fintech-api-gateway            | routing, auth check, rate limit, correlation ID              | business rules, ledger posting, payment execution |
| fintech-auth-service           | credentials, token, refresh token, roles                     | customer profile, KYC, wallet                     |
| fintech-user-service           | customer profile, user status                                | password, token, KYC approval                     |
| fintech-kyc-service            | KYC profile, KYC state machine, review result                | user credential, wallet, ledger account           |
| fintech-wallet-service         | wallet lifecycle, wallet status, transfer request            | source-of-truth balance, ledger postings          |
| fintech-ledger-service         | ledger account, journal entry, posting, balance, reversal    | payment status, wallet profile, loan state        |
| fintech-payment-service        | payment lifecycle, payment routing, refund, provider attempt | ledger storage, loan schedule, KYC                |
| fintech-risk-service           | risk rules, risk score, risk decision                        | payment execution, loan approval final decision   |
| fintech-loan-service           | loan lifecycle, repayment schedule, installment status       | payment rail, ledger posting implementation       |
| fintech-settlement-service     | settlement batch, fee calculation, net amount                | payment execution, reconciliation matching        |
| fintech-reconciliation-service | statement import, matching, mismatch resolution              | ledger posting, payment execution                 |
| fintech-notification-service   | notification template, notification attempt                  | business state transition                         |
| fintech-audit-service          | immutable audit event log                                    | original domain entity                            |
| fintech-report-service         | report read model, summary data                              | source-of-truth transaction data                  |

---

## 5. Detailed Service Boundaries

# 5.1 fintech-api-gateway

## Responsibility

The API Gateway is the entry point for external clients.

It handles:

```txt
request routing
authentication enforcement
authorization filter
correlation ID propagation
rate limiting
request logging
CORS if needed
```

## Owns

```txt
gateway routes
security filters
rate limit configuration
correlation ID filter
```

## Does Not Own

```txt
user registration business logic
KYC approval
wallet balance
ledger posting
payment execution
loan approval
settlement calculation
reconciliation
```

## Communicates With

```txt
auth-service
user-service
kyc-service
wallet-service
payment-service
loan-service
report-service
```

## Database

Usually no dedicated business database.

Optional:

```txt
gateway_config_db
```

Only if dynamic route/config management is needed.

---

# 5.2 fintech-auth-service

## Responsibility

The Auth Service owns authentication and authorization identity.

It handles:

```txt
user credential registration
login
password hashing
access token issuing
refresh token issuing
logout
role assignment
token validation support
```

## Owns

```txt
credentials
password hash
refresh tokens
roles
login attempts
```

## Does Not Own

```txt
customer profile
KYC information
wallet
ledger account
loan application
payment history
```

## Main APIs

```txt
POST /auth/register
POST /auth/login
POST /auth/refresh
POST /auth/logout
GET  /auth/me
```

## Events Published

```txt
user.registered.v1
user.login_succeeded.v1
user.login_failed.v1
```

## Database

```txt
auth_db
```

Main tables:

```txt
auth_users
auth_credentials
refresh_tokens
roles
user_roles
login_attempts
outbox_events
```

---

# 5.3 fintech-user-service

## Responsibility

The User Service owns customer profile and customer status.

It handles:

```txt
customer profile creation
customer personal information
customer status
customer type
profile update
```

## Owns

```txt
customer profile
customer status
customer type
contact information
```

## Does Not Own

```txt
password
token
KYC review
wallet
ledger
payment
loan
```

## Main APIs

```txt
GET  /users/me
GET  /users/{userId}
PUT  /users/me/profile
PATCH /users/{userId}/status
```

## Events Consumed

```txt
user.registered.v1
```

## Events Published

```txt
customer.profile_created.v1
customer.status_changed.v1
```

## Database

```txt
user_db
```

Main tables:

```txt
customers
customer_contacts
customer_status_history
outbox_events
```

---

# 5.4 fintech-kyc-service

## Responsibility

The KYC Service owns customer verification workflow.

It handles:

```txt
KYC submission
mock document reference
KYC review
KYC approval
KYC rejection
KYC state transition
```

## Owns

```txt
KYC profile
KYC document metadata
KYC review status
KYC rejection reason
KYC reviewer note
```

## Does Not Own

```txt
user credential
wallet creation
ledger account creation
risk rules
```

## Main APIs

```txt
POST /kyc/submissions
GET  /kyc/profiles/{customerId}
POST /kyc/profiles/{kycId}/submit
POST /kyc/profiles/{kycId}/approve
POST /kyc/profiles/{kycId}/reject
```

## Events Published

```txt
kyc.submitted.v1
kyc.approved.v1
kyc.rejected.v1
```

## Events Consumed

```txt
customer.profile_created.v1
```

## Database

```txt
kyc_db
```

Main tables:

```txt
kyc_profiles
kyc_documents
kyc_reviews
kyc_status_history
outbox_events
```

---

# 5.5 fintech-wallet-service

## Responsibility

The Wallet Service owns wallet lifecycle and wallet-facing operations.

It handles:

```txt
wallet creation
wallet activation
wallet freezing
wallet closing
internal transfer request
wallet summary query
```

Important:

```txt
wallet-service does not own source-of-truth balance.
ledger-service owns source-of-truth balance.
```

## Owns

```txt
wallet
wallet status
wallet type
wallet owner mapping
linked ledger account ID
transfer request record
```

## Does Not Own

```txt
ledger posting
balance calculation source of truth
payment execution
risk rule
KYC approval
```

## Main APIs

```txt
POST /wallets
GET  /wallets/{walletId}
GET  /wallets/{walletId}/balance
POST /wallets/{walletId}/freeze
POST /wallets/{walletId}/unfreeze
POST /wallets/{walletId}/close
POST /wallets/transfers
```

## Synchronous Calls

```txt
wallet-service → ledger-service
wallet-service → risk-service
```

## Events Consumed

```txt
kyc.approved.v1
ledger.transaction_posted.v1
```

## Events Published

```txt
wallet.created.v1
wallet.frozen.v1
wallet.unfrozen.v1
wallet.closed.v1
wallet.transfer_requested.v1
wallet.transfer_completed.v1
wallet.transfer_failed.v1
```

## Database

```txt
wallet_db
```

Main tables:

```txt
wallets
wallet_status_history
wallet_transfer_requests
idempotency_keys
outbox_events
```

---

# 5.6 fintech-ledger-service

## Responsibility

The Ledger Service is the financial source of truth.

It handles:

```txt
ledger account creation
journal entry posting
debit/credit validation
balance calculation
statement query
transaction reversal
financial audit trail
```

This is the most important service in the platform.

## Owns

```txt
ledger accounts
journal entries
postings
financial transaction reference
account balance calculation
reversal transaction
ledger idempotency
```

## Does Not Own

```txt
payment status
loan status
wallet lifecycle
customer profile
KYC status
```

## Main APIs

```txt
POST /ledger/accounts
POST /ledger/journal-entries
POST /ledger/journal-entries/{entryId}/reverse
GET  /ledger/accounts/{accountId}/balance
GET  /ledger/accounts/{accountId}/statement
GET  /ledger/transactions/{transactionRef}
```

## Business Rules

```txt
A journal entry must contain at least two postings.
Total debit must equal total credit.
Posting amount must be greater than zero.
Posted journal entries are immutable.
Reversal must create a new journal entry.
Balance is derived from postings.
Duplicate idempotency key must not create duplicate postings.
```

## Events Published

```txt
ledger.account_created.v1
ledger.transaction_posted.v1
ledger.transaction_reversed.v1
```

## Database

```txt
ledger_db
```

Main tables:

```txt
ledger_accounts
journal_entries
postings
idempotency_keys
outbox_events
```

---

# 5.7 fintech-payment-service

## Responsibility

The Payment Service owns payment lifecycle and payment routing.

It handles:

```txt
payment initiation
idempotency validation
risk check request
payment rail routing
mock provider execution
provider callback
retry
failure handling
refund
reversal request
```

## Owns

```txt
payment
payment status
payment attempt
payment method
payment rail
payment refund
provider reference
```

## Does Not Own

```txt
ledger posting storage
risk rules
wallet status
loan state
settlement batch
```

## Main APIs

```txt
POST /payments
GET  /payments/{paymentId}
POST /payments/{paymentId}/confirm
POST /payments/{paymentId}/refund
POST /payments/provider-callbacks/mock
```

## Synchronous Calls

```txt
payment-service → risk-service
payment-service → ledger-service
payment-service → wallet-service if wallet validation is needed
```

## Events Published

```txt
payment.initiated.v1
payment.risk_approved.v1
payment.risk_rejected.v1
payment.processing.v1
payment.succeeded.v1
payment.failed.v1
payment.refunded.v1
payment.reversed.v1
```

## Events Consumed

Optional:

```txt
ledger.transaction_posted.v1
```

## Database

```txt
payment_db
```

Main tables:

```txt
payments
payment_attempts
payment_refunds
payment_status_history
idempotency_keys
outbox_events
```

---

# 5.8 fintech-risk-service

## Responsibility

The Risk Service owns risk evaluation and rule-based decisioning.

It handles:

```txt
payment risk evaluation
loan risk evaluation
velocity check
blacklist check
amount limit rule
mock credit scoring
risk decision storage
```

## Owns

```txt
risk rules
risk evaluation
risk score
risk decision
blacklist
velocity records
```

## Does Not Own

```txt
payment execution
loan approval final state
ledger posting
wallet balance
```

## Main APIs

```txt
POST /risk/payments/evaluate
POST /risk/loans/evaluate
GET  /risk/evaluations/{evaluationId}
POST /risk/rules
PATCH /risk/rules/{ruleId}
```

## Events Published

```txt
risk.payment_evaluated.v1
risk.loan_evaluated.v1
```

## Events Consumed

Optional:

```txt
payment.initiated.v1
loan.submitted.v1
```

## Database

```txt
risk_db
```

Main tables:

```txt
risk_rules
risk_evaluations
risk_decisions
blacklisted_users
velocity_counters
outbox_events
```

---

# 5.9 fintech-loan-service

## Responsibility

The Loan Service owns loan lifecycle.

It handles:

```txt
loan application
loan risk evaluation request
loan approval
loan rejection
mock funding
loan disbursement
repayment schedule
installment repayment
overdue detection
loan closure
```

## Owns

```txt
loan application
loan state
loan contract
repayment schedule
installment
loan status history
```

## Does Not Own

```txt
payment execution implementation
ledger posting implementation
risk rule implementation
customer profile source of truth
```

## Main APIs

```txt
POST /loans/applications
GET  /loans/{loanId}
POST /loans/{loanId}/approve
POST /loans/{loanId}/reject
POST /loans/{loanId}/fund
POST /loans/{loanId}/disburse
POST /loans/{loanId}/repayments
GET  /loans/{loanId}/schedule
```

## Synchronous Calls

```txt
loan-service → risk-service
loan-service → payment-service
loan-service → ledger-service
loan-service → user-service if customer verification is needed
```

## Events Published

```txt
loan.submitted.v1
loan.approved.v1
loan.rejected.v1
loan.funded.v1
loan.disbursed.v1
repayment.schedule_generated.v1
repayment.received.v1
loan.overdue.v1
loan.closed.v1
```

## Database

```txt
loan_db
```

Main tables:

```txt
loans
loan_applications
loan_status_history
repayment_schedules
installments
loan_repayments
outbox_events
```

---

# 5.10 fintech-settlement-service

## Responsibility

The Settlement Service owns settlement batch generation and settlement calculation.

It handles:

```txt
collect successful payments
group payments by merchant/period
calculate gross amount
calculate platform fee
calculate net amount
create settlement batch
complete settlement batch
```

## Owns

```txt
settlement batch
settlement item
fee calculation result
net settlement amount
settlement status
```

## Does Not Own

```txt
payment execution
ledger transaction source of truth
bank statement import
```

## Main APIs

```txt
POST /settlements/batches
GET  /settlements/batches/{batchId}
POST /settlements/batches/{batchId}/complete
GET  /settlements/batches/{batchId}/items
```

## Events Consumed

```txt
payment.succeeded.v1
payment.refunded.v1
```

## Events Published

```txt
settlement.batch_created.v1
settlement.batch_completed.v1
```

## Database

```txt
settlement_db
```

Main tables:

```txt
settlement_batches
settlement_items
settlement_status_history
outbox_events
```

---

# 5.11 fintech-reconciliation-service

## Responsibility

The Reconciliation Service owns statement import and matching logic.

It handles:

```txt
import mock bank statement CSV
normalize statement records
run matching job
detect missing internal record
detect missing external record
detect amount mismatch
detect duplicated transaction
resolve mismatch
```

## Owns

```txt
statement file
statement record
reconciliation job
reconciliation match
reconciliation mismatch
resolution note
```

## Does Not Own

```txt
ledger posting
payment execution
settlement calculation
```

## Main APIs

```txt
POST /reconciliation/statements
POST /reconciliation/jobs
GET  /reconciliation/jobs/{jobId}
GET  /reconciliation/mismatches
POST /reconciliation/mismatches/{mismatchId}/resolve
```

## Synchronous Calls

```txt
reconciliation-service → payment-service
reconciliation-service → ledger-service
```

Alternative:

```txt
reconciliation-service reads local projection built from payment/ledger events
```

## Events Published

```txt
reconciliation.job_completed.v1
reconciliation.mismatch_detected.v1
reconciliation.mismatch_resolved.v1
```

## Database

```txt
reconciliation_db
```

Main tables:

```txt
statement_files
statement_records
reconciliation_jobs
reconciliation_matches
reconciliation_mismatches
mismatch_resolution_history
outbox_events
```

---

# 5.12 fintech-notification-service

## Responsibility

The Notification Service owns notification delivery.

It handles:

```txt
consume domain events
select notification template
send mock email
send mock SMS
send mock webhook
store notification attempt
```

## Owns

```txt
notification template
notification log
notification attempt
delivery status
```

## Does Not Own

```txt
business state transition
payment status
loan status
KYC decision
```

## Main APIs

```txt
GET /notifications
GET /notifications/{notificationId}
POST /notifications/test
```

## Events Consumed

```txt
kyc.approved.v1
wallet.created.v1
payment.succeeded.v1
payment.failed.v1
payment.refunded.v1
loan.approved.v1
loan.disbursed.v1
repayment.received.v1
reconciliation.mismatch_detected.v1
```

## Database

```txt
notification_db
```

Main tables:

```txt
notification_templates
notification_logs
notification_attempts
```

---

# 5.13 fintech-audit-service

## Responsibility

The Audit Service owns immutable audit logs.

It handles:

```txt
consume critical events
store actor/action/resource/timestamp
store before/after state when available
store correlation ID
query audit logs
```

## Owns

```txt
audit log
audit event payload
audit search index if needed
```

## Does Not Own

```txt
original business entity
business state transition
business approval decision
```

## Main APIs

```txt
GET /audit/logs
GET /audit/logs/{auditId}
GET /audit/logs?correlationId=...
```

## Events Consumed

```txt
all critical domain events
```

## Database

```txt
audit_db
```

Main tables:

```txt
audit_logs
audit_event_payloads
```

---

# 5.14 fintech-report-service

## Responsibility

The Report Service owns operational reports and read models.

It handles:

```txt
payment summary
wallet summary
loan summary
settlement summary
reconciliation summary
```

## Owns

```txt
report read model
summary table
aggregated metrics
```

## Does Not Own

```txt
source-of-truth payment
source-of-truth ledger
source-of-truth loan
```

## Main APIs

```txt
GET /reports/payments
GET /reports/wallets
GET /reports/loans
GET /reports/settlements
GET /reports/reconciliation
```

## Events Consumed

```txt
ledger.transaction_posted.v1
payment.succeeded.v1
payment.failed.v1
payment.refunded.v1
loan.submitted.v1
loan.disbursed.v1
repayment.received.v1
settlement.batch_completed.v1
reconciliation.mismatch_detected.v1
```

## Database

```txt
report_db
```

Main tables:

```txt
payment_report_daily
wallet_report_daily
loan_report_daily
settlement_report_daily
reconciliation_report_daily
```

---

## 6. Cross-Service Communication Matrix

| From                  | To                   | Type     | Purpose                                    |
| --------------------- | -------------------- | -------- | ------------------------------------------ |
| api-gateway           | auth-service         | Sync API | login/register/token                       |
| api-gateway           | wallet-service       | Sync API | wallet APIs                                |
| api-gateway           | payment-service      | Sync API | payment APIs                               |
| api-gateway           | loan-service         | Sync API | loan APIs                                  |
| kyc-service           | wallet-service       | Event    | create wallet after KYC approval           |
| wallet-service        | ledger-service       | Sync API | create account, post transfer, get balance |
| wallet-service        | risk-service         | Sync API | transfer risk check                        |
| payment-service       | risk-service         | Sync API | payment risk check                         |
| payment-service       | ledger-service       | Sync API | payment posting, refund reversal           |
| loan-service          | risk-service         | Sync API | credit scoring                             |
| loan-service          | payment-service      | Sync API | disbursement and repayment                 |
| loan-service          | ledger-service       | Sync API | loan ledger posting if needed              |
| payment-service       | settlement-service   | Event    | settlement from successful payments        |
| payment-service       | notification-service | Event    | notify payment result                      |
| all critical services | audit-service        | Event    | audit trail                                |
| ledger/payment/loan   | report-service       | Event    | reporting projections                      |

---

## 7. Shared Library Boundary

## 7.1 fintech-common-java Can Contain

```txt
ApiResponse
ErrorCode
BusinessException
CorrelationIdFilter
Logging configuration
Kafka event envelope
Outbox base entity
Idempotency helper
Money value object
Security claim utility
Date/time utility
Testcontainers helper
```

## 7.2 fintech-common-java Must Not Contain

```txt
Payment entity
Loan entity
Wallet entity
Ledger journal entity
KYC profile entity
Risk decision entity
Settlement batch entity
Reconciliation mismatch entity
```

Reason:

```txt
Business concepts should stay inside the service that owns them.
```

---

## 8. Contract Boundary

`fintech-contracts` owns external contracts.

It may contain:

```txt
OpenAPI specs
AsyncAPI specs
JSON event schemas
shared enum definitions for contracts only
sample request/response payloads
```

It should not contain service implementation logic.

---

## 9. Database Boundary Rules

## 9.1 Allowed

```txt
service reads its own database
service writes its own database
service calls another service API
service consumes event from another service
service builds local read model from events
```

## 9.2 Not Allowed

```txt
service queries another service database directly
service updates another service database directly
service joins tables across service databases
service shares JPA entities with another service
```

---

## 10. Example: Wallet Transfer Boundary

## Flow

```txt
Customer requests transfer
→ wallet-service validates wallet status
→ wallet-service checks source wallet balance from ledger-service
→ wallet-service calls risk-service
→ wallet-service requests ledger-service to post journal entry
→ ledger-service validates debit = credit
→ ledger-service stores postings
→ ledger-service publishes ledger.transaction_posted.v1
→ notification-service sends notification
→ audit-service stores event
```

## Ownership

| Data                    | Owner                |
| ----------------------- | -------------------- |
| Wallet status           | wallet-service       |
| Balance source of truth | ledger-service       |
| Risk decision           | risk-service         |
| Notification log        | notification-service |
| Audit log               | audit-service        |

---

## 11. Example: Payment Boundary

## Flow

```txt
Customer initiates payment
→ payment-service creates payment
→ payment-service calls risk-service
→ payment-service routes payment to mock provider
→ payment-service receives provider result
→ payment-service calls ledger-service to post transaction
→ payment-service publishes payment.succeeded.v1
→ settlement-service consumes payment.succeeded.v1
→ notification-service consumes payment.succeeded.v1
→ audit-service consumes payment.succeeded.v1
```

## Ownership

| Data             | Owner                |
| ---------------- | -------------------- |
| Payment status   | payment-service      |
| Provider attempt | payment-service      |
| Risk decision    | risk-service         |
| Ledger posting   | ledger-service       |
| Settlement batch | settlement-service   |
| Notification     | notification-service |
| Audit log        | audit-service        |

---

## 12. Example: Loan Boundary

## Flow

```txt
Borrower applies for loan
→ loan-service stores loan application
→ loan-service calls risk-service for credit scoring
→ admin approves loan
→ investor funds loan
→ loan-service calls payment-service to disburse
→ payment-service calls ledger-service to post movement
→ loan-service generates repayment schedule
→ borrower repays installment
→ payment-service processes repayment
→ loan-service updates installment status
```

## Ownership

| Data                  | Owner           |
| --------------------- | --------------- |
| Loan application      | loan-service    |
| Credit score decision | risk-service    |
| Payment execution     | payment-service |
| Ledger movement       | ledger-service  |
| Repayment schedule    | loan-service    |
| Installment status    | loan-service    |

---

## 13. Anti-Patterns To Avoid

## 13.1 Shared Database Anti-Pattern

Do not let multiple services read/write the same business tables.

Bad:

```txt
payment-service writes ledger_entries table
wallet-service writes ledger_entries table
loan-service writes ledger_entries table
```

Good:

```txt
payment-service calls ledger-service
wallet-service calls ledger-service
loan-service calls ledger-service
```

---

## 13.2 Common Domain Model Anti-Pattern

Bad:

```txt
fintech-common-java contains PaymentStatus, LoanStatus, WalletStatus with business methods
```

Good:

```txt
Each service owns its own status enum and state transition rules.
Contracts may define external status values when needed.
```

---

## 13.3 API Gateway Business Logic Anti-Pattern

Bad:

```txt
API Gateway checks if wallet has enough balance.
API Gateway calculates loan repayment schedule.
API Gateway posts ledger entries.
```

Good:

```txt
API Gateway only routes and applies cross-cutting filters.
```

---

## 13.4 Direct Balance Mutation Anti-Pattern

Bad:

```txt
wallet.balance = wallet.balance - amount
```

Good:

```txt
ledger-service posts debit and credit postings.
wallet-service queries balance from ledger.
```

---

## 14. Boundary Review Checklist

Before implementing or changing a feature, check:

```txt
[ ] Which service owns this business capability?
[ ] Which service owns the data?
[ ] Does this feature require synchronous decision or async event?
[ ] Are we directly querying another service database?
[ ] Are we putting business domain model into common-java?
[ ] Is the API Gateway staying thin?
[ ] Is financial movement going through ledger-service?
[ ] Is idempotency required?
[ ] Is audit event required?
[ ] Is a domain event required?
[ ] Is the state transition valid?
```

---

## 15. Summary

The FinTech Core Platform follows these service boundary rules:

```txt
1. Each service owns one clear business capability.
2. Each service owns its own database.
3. Services communicate through APIs and events.
4. Business domain models are not shared through common-java.
5. API Gateway does not contain business logic.
6. Ledger Service is the financial source of truth.
7. Wallet balance is derived from ledger postings.
8. Financial operations must be idempotent and auditable.
```
