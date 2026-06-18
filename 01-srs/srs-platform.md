# Software Requirements Specification — FinTech Core Platform

## 1. Document Information

| Field          | Value                                                              |
| -------------- | ------------------------------------------------------------------ |
| Project        | FinTech Core Platform                                              |
| Document       | Software Requirements Specification                                |
| File           | `01-srs/srs-platform.md`                                           |
| Version        | v0.1                                                               |
| Status         | Draft                                                              |
| Owner          | Project Maintainer                                                 |
| Tech Stack     | Java 21, Spring Boot 3.x, PostgreSQL, Redis, Kafka, Docker Compose |
| Purpose        | Learning, portfolio, FinTech/banking domain simulation             |
| Production Use | No                                                                 |

---

## 2. Introduction

### 2.1 Purpose

This document defines the software requirements for the FinTech Core Platform.

The platform is a microservice-based financial system simulation designed to help developers learn and demonstrate real-world FinTech and banking domain knowledge.

The system covers:

* Customer onboarding
* Authentication and authorization
* KYC verification
* Wallet management
* Double-entry ledger
* Internal wallet transfer
* Payment processing
* Payment routing
* Risk evaluation
* Loan lifecycle
* Repayment schedule
* Settlement
* Reconciliation
* Notification
* Audit logging
* Reporting

The project is built using Java and Spring Boot with a polyrepo microservice architecture.

---

### 2.2 Intended Audience

This SRS is intended for:

* Backend developer
* System designer
* Technical interviewer
* Recruiter reviewing portfolio
* Future project maintainer
* Product/domain learner
* QA/test writer
* Documentation maintainer

---

### 2.3 Project Motivation

Most beginner backend projects focus on CRUD operations. However, financial systems require much more than CRUD.

A realistic FinTech system must answer questions such as:

* Where did the money come from?
* Where did the money go?
* Why was a user charged?
* Why did a payment fail?
* Was the request processed more than once?
* Is the ledger balanced?
* Can we reverse a transaction?
* Can we reconcile internal records with external bank statements?
* Who approved a KYC profile?
* Who approved a loan?
* When did an installment become overdue?
* Can we audit every critical action?

This project exists to simulate those problems in a practical microservice system.

---

## 3. Project Overview

### 3.1 Product Name

FinTech Core Platform

---

### 3.2 Product Description

The FinTech Core Platform is a simulated digital finance platform that supports customer onboarding, wallet creation, money movement, payment processing, lending, settlement, reconciliation, audit, and reporting.

The system does not process real money. Instead, it models financial operations using realistic domain rules and technical patterns commonly found in FinTech and banking systems.

---

### 3.3 Main Business Capabilities

The platform supports the following business capabilities:

1. Customer registration and authentication.
2. Customer profile management.
3. KYC submission and approval.
4. Wallet creation after KYC approval.
5. Ledger account creation.
6. Double-entry ledger posting.
7. Wallet-to-wallet transfer.
8. Payment initiation and routing.
9. Payment risk evaluation.
10. Payment retry, failure, refund, and reversal.
11. Loan application and credit scoring.
12. Loan approval, funding, disbursement, repayment, and overdue detection.
13. Settlement batch generation.
14. External statement import.
15. Reconciliation mismatch detection.
16. Notification sending.
17. Audit trail collection.
18. Operational reporting.

---

## 4. System Scope

### 4.1 In Scope

The system shall include:

* API Gateway
* Auth Service
* User Service
* KYC Service
* Wallet Service
* Ledger Service
* Payment Service
* Risk Service
* Loan Service
* Settlement Service
* Reconciliation Service
* Notification Service
* Audit Service
* Report Service
* Shared contracts
* Shared Java common library
* Local development environment
* Documentation repository
* Basic infrastructure manifests

---

### 4.2 Out of Scope

The system shall not include:

* Real bank integration
* Real card network integration
* Real KYC vendor integration
* Real AML screening provider
* Real credit bureau integration
* Real PCI DSS-compliant card storage
* Real money processing
* Real customer data
* Real regulatory reporting
* Real production-grade treasury management
* Real mobile application
* Real front-end application

---

### 4.3 Assumptions

The project assumes:

1. All money amounts are simulated.
2. External providers are mocked.
3. KYC review is manual or mock automated.
4. Risk scoring is rule-based, not machine learning based.
5. PostgreSQL is used for service databases.
6. Kafka is used for asynchronous event propagation.
7. Redis is used for caching, idempotency, and rate limiting where needed.
8. Each service owns its own database.
9. Services do not directly access each other’s databases.
10. Local development is managed using Docker Compose.

---

## 5. System Context

### 5.1 High-Level Context

```txt
Customer / Admin / Ops
        |
        v
fintech-api-gateway
        |
        +-------------------+
        |                   |
        v                   v
 auth-service          business services
                            |
                            v
          wallet / ledger / payment / loan / risk
                            |
                            v
        settlement / reconciliation / notification / audit / report
```

---

### 5.2 External Actors

| Actor                        | Description                                                 |
| ---------------------------- | ----------------------------------------------------------- |
| Customer                     | End user who owns wallet, makes payments, applies for loans |
| Admin                        | Back-office user who reviews KYC and loan applications      |
| Risk Officer                 | User who reviews risky payment or loan cases                |
| Finance/Ops Officer          | User who handles settlement and reconciliation              |
| System Operator              | User who monitors system health, logs, metrics, and traces  |
| Mock Payment Provider        | Simulated external payment rail                             |
| Mock Bank Statement Provider | Simulated external bank statement source                    |

---

## 6. Service Overview

### 6.1 Service List

| Service                        | Main Responsibility                                                  |
| ------------------------------ | -------------------------------------------------------------------- |
| fintech-api-gateway            | Route API requests, apply authentication, rate limit, correlation ID |
| fintech-auth-service           | Register, login, token issuing, refresh token, role access           |
| fintech-user-service           | Customer profile and user status                                     |
| fintech-kyc-service            | KYC submission, review, approval, rejection                          |
| fintech-wallet-service         | Wallet lifecycle and transfer request                                |
| fintech-ledger-service         | Double-entry accounting source of truth                              |
| fintech-payment-service        | Payment initiation, routing, execution, refund                       |
| fintech-risk-service           | Payment and loan risk evaluation                                     |
| fintech-loan-service           | Loan lifecycle, repayment schedule, overdue detection                |
| fintech-settlement-service     | Settlement batch generation and fee calculation                      |
| fintech-reconciliation-service | Bank statement import and mismatch detection                         |
| fintech-notification-service   | Mock email/SMS/webhook notification                                  |
| fintech-audit-service          | Immutable audit log                                                  |
| fintech-report-service         | Operational reporting                                                |
| fintech-contracts              | API contracts, event contracts, schema definitions                   |
| fintech-common-java            | Shared technical library                                             |
| fintech-local-dev              | Docker Compose local orchestration                                   |
| fintech-infra                  | Deployment and infrastructure configuration                          |
| fintech-docs                   | Documentation and domain knowledge                                   |

---

## 7. Core Domain Concepts

### 7.1 Customer

A user of the platform. A customer can register, complete KYC, own wallets, transfer money, initiate payments, and apply for loans.

---

### 7.2 KYC Profile

A verification profile used to determine whether a customer is allowed to use financial services.

KYC states:

```txt
PENDING
→ SUBMITTED
→ UNDER_REVIEW
→ APPROVED
→ REJECTED
```

---

### 7.3 Wallet

A customer-facing container for financial activity.

A wallet has:

* wallet ID
* owner ID
* currency
* status
* type
* linked ledger account ID

Important rule:

```txt
Wallet balance is not the source of truth.
Ledger postings are the source of truth.
```

---

### 7.4 Ledger Account

An account inside the ledger system.

Examples:

* Customer wallet account
* Platform clearing account
* Merchant receivable account
* Fee revenue account
* Loan principal account
* Interest income account

---

### 7.5 Journal Entry

A financial transaction containing multiple postings.

A journal entry must satisfy:

```txt
Total debit = Total credit
```

---

### 7.6 Posting

A debit or credit line inside a journal entry.

Example:

| Account           |   Debit |  Credit |
| ----------------- | ------: | ------: |
| Customer A Wallet | 100,000 |       0 |
| Customer B Wallet |       0 | 100,000 |

---

### 7.7 Payment

A request to move money from one party to another.

Payment states:

```txt
INITIATED
→ RISK_CHECKING
→ RISK_APPROVED
→ PROCESSING
→ SUCCEEDED
→ FAILED
→ REFUNDED
→ REVERSED
```

---

### 7.8 Payment Rail

A route used to execute a payment.

Supported rails in this project:

* Internal wallet transfer
* Mock bank transfer
* Mock card network
* Mock QR payment

---

### 7.9 Risk Decision

A decision returned by the risk service.

Risk decisions:

```txt
APPROVE
REVIEW
REJECT
```

---

### 7.10 Loan

A credit product where a borrower receives money and repays over time.

Loan states:

```txt
DRAFT
→ SUBMITTED
→ UNDER_REVIEW
→ APPROVED
→ REJECTED
→ FUNDED
→ DISBURSED
→ ACTIVE
→ OVERDUE
→ CLOSED
→ DEFAULTED
```

---

### 7.11 Settlement

The process of grouping completed payments and calculating final payable or receivable amounts.

Settlement concepts:

* settlement batch
* settlement item
* gross amount
* platform fee
* net amount
* merchant receivable
* settlement status

---

### 7.12 Reconciliation

The process of comparing internal records with external records.

Mismatch types:

* missing internal record
* missing external record
* amount mismatch
* duplicated transaction
* currency mismatch
* status mismatch

---

### 7.13 Audit Log

An immutable record of sensitive or business-critical action.

Audit data includes:

* actor ID
* action
* resource type
* resource ID
* correlation ID
* request ID
* timestamp
* before state
* after state

---

## 8. Business Rules

### 8.1 General Financial Rules

| Rule ID    | Rule                                                               |
| ---------- | ------------------------------------------------------------------ |
| BR-FIN-001 | Every financial transaction must be traceable.                     |
| BR-FIN-002 | Every financial write operation must support idempotency.          |
| BR-FIN-003 | No service may directly mutate another service’s data.             |
| BR-FIN-004 | Financial records must not be physically deleted.                  |
| BR-FIN-005 | Financial corrections must be done through reversal or adjustment. |
| BR-FIN-006 | All financial events must include correlation ID.                  |
| BR-FIN-007 | Amount must be stored in minor unit, such as VND dong or cents.    |
| BR-FIN-008 | Currency must be explicitly stored.                                |

---

### 8.2 Ledger Rules

| Rule ID       | Rule                                                              |
| ------------- | ----------------------------------------------------------------- |
| BR-LEDGER-001 | A journal entry must contain at least two postings.               |
| BR-LEDGER-002 | Total debit must equal total credit.                              |
| BR-LEDGER-003 | Posting amount must be greater than zero.                         |
| BR-LEDGER-004 | A journal entry must belong to exactly one transaction reference. |
| BR-LEDGER-005 | A posted journal entry cannot be updated.                         |
| BR-LEDGER-006 | A posted journal entry cannot be deleted.                         |
| BR-LEDGER-007 | Reversal must create a new journal entry.                         |
| BR-LEDGER-008 | Balance must be derived from postings.                            |
| BR-LEDGER-009 | Duplicate idempotency key must return the original result.        |

---

### 8.3 Wallet Rules

| Rule ID       | Rule                                                       |
| ------------- | ---------------------------------------------------------- |
| BR-WALLET-001 | A wallet can only be created for an approved KYC customer. |
| BR-WALLET-002 | A wallet must be linked to a ledger account.               |
| BR-WALLET-003 | Frozen wallet cannot initiate transfer.                    |
| BR-WALLET-004 | Closed wallet cannot initiate or receive transfer.         |
| BR-WALLET-005 | Transfer amount must be greater than zero.                 |
| BR-WALLET-006 | Source wallet must have sufficient available balance.      |
| BR-WALLET-007 | Wallet service must not directly mutate balance.           |

---

### 8.4 Payment Rules

| Rule ID    | Rule                                                                  |
| ---------- | --------------------------------------------------------------------- |
| BR-PAY-001 | Payment must have idempotency key.                                    |
| BR-PAY-002 | Payment must be risk checked before execution.                        |
| BR-PAY-003 | Payment amount must be greater than zero.                             |
| BR-PAY-004 | Payment must have payer, payee, amount, currency, and payment method. |
| BR-PAY-005 | Payment provider timeout must not automatically mean payment failure. |
| BR-PAY-006 | Payment success must be posted to ledger.                             |
| BR-PAY-007 | Refund must reference original successful payment.                    |
| BR-PAY-008 | Refund must create reverse ledger transaction.                        |
| BR-PAY-009 | Failed payment must not create final money movement posting.          |

---

### 8.5 Risk Rules

| Rule ID     | Rule                                                                                               |
| ----------- | -------------------------------------------------------------------------------------------------- |
| BR-RISK-001 | Large transactions may require review.                                                             |
| BR-RISK-002 | Too many transactions in short time may be rejected or reviewed.                                   |
| BR-RISK-003 | Blacklisted users must be rejected.                                                                |
| BR-RISK-004 | New device or new IP may increase risk score.                                                      |
| BR-RISK-005 | Loan risk must consider income, requested amount, credit history mock, and repayment history mock. |

---

### 8.6 Loan Rules

| Rule ID     | Rule                                                     |
| ----------- | -------------------------------------------------------- |
| BR-LOAN-001 | Only KYC-approved customers can apply for loans.         |
| BR-LOAN-002 | Loan amount must be greater than zero.                   |
| BR-LOAN-003 | Loan application must be risk evaluated.                 |
| BR-LOAN-004 | Rejected loan cannot be disbursed.                       |
| BR-LOAN-005 | Approved loan must be funded before disbursement.        |
| BR-LOAN-006 | Disbursement must create ledger postings.                |
| BR-LOAN-007 | Repayment schedule must be generated after disbursement. |
| BR-LOAN-008 | Late installment must be marked overdue.                 |
| BR-LOAN-009 | Loan is closed when all installments are paid.           |

---

### 8.7 Settlement Rules

| Rule ID       | Rule                                                          |
| ------------- | ------------------------------------------------------------- |
| BR-SETTLE-001 | Only successful payments can be included in settlement batch. |
| BR-SETTLE-002 | Settlement batch must have period start and period end.       |
| BR-SETTLE-003 | Platform fee must be calculated for each settlement item.     |
| BR-SETTLE-004 | Net amount equals gross amount minus platform fee.            |
| BR-SETTLE-005 | Settled batch cannot be modified.                             |

---

### 8.8 Reconciliation Rules

| Rule ID      | Rule                                                          |
| ------------ | ------------------------------------------------------------- |
| BR-RECON-001 | Statement file must be stored before reconciliation.          |
| BR-RECON-002 | Statement records must be normalized.                         |
| BR-RECON-003 | Matching should use reference ID, amount, currency, and date. |
| BR-RECON-004 | Missing internal record must create mismatch.                 |
| BR-RECON-005 | Missing external record must create mismatch.                 |
| BR-RECON-006 | Amount difference must create amount mismatch.                |
| BR-RECON-007 | Resolved mismatch must keep resolution history.               |

---

## 9. Functional Requirements

## 9.1 API Gateway Requirements

### FR-GW-001 Route Requests

The system shall route external API requests to the corresponding backend service.

### FR-GW-002 Authentication Enforcement

The system shall reject protected requests without a valid access token.

### FR-GW-003 Role-Based Routing

The system shall enforce role-based access for admin, customer, risk officer, and finance officer APIs.

### FR-GW-004 Correlation ID

The system shall generate or propagate correlation ID for every request.

### FR-GW-005 Rate Limiting

The system should support basic rate limiting for sensitive APIs such as login, payment, and transfer.

---

## 9.2 Auth Service Requirements

### FR-AUTH-001 Register User

The system shall allow a user to register using email and password.

### FR-AUTH-002 Login

The system shall authenticate user credentials and issue access token and refresh token.

### FR-AUTH-003 Refresh Token

The system shall allow a valid refresh token to issue a new access token.

### FR-AUTH-004 Logout

The system shall allow a user to logout and invalidate refresh token.

### FR-AUTH-005 Password Hashing

The system shall store only hashed passwords.

### FR-AUTH-006 Role Management

The system shall support at least these roles:

* CUSTOMER
* ADMIN
* RISK_OFFICER
* FINANCE_OFFICER
* SYSTEM

---

## 9.3 User Service Requirements

### FR-USER-001 Create Customer Profile

The system shall create a customer profile after user registration.

### FR-USER-002 Get Profile

The system shall allow a customer to view their profile.

### FR-USER-003 Update Profile

The system shall allow a customer to update allowed profile fields.

### FR-USER-004 User Status

The system shall maintain user status:

```txt
ACTIVE
SUSPENDED
CLOSED
```

---

## 9.4 KYC Service Requirements

### FR-KYC-001 Submit KYC

The system shall allow a customer to submit KYC information.

### FR-KYC-002 Upload Mock Document

The system shall allow a customer to upload or reference mock identity documents.

### FR-KYC-003 Review KYC

The system shall allow admin to review submitted KYC profile.

### FR-KYC-004 Approve KYC

The system shall allow admin to approve KYC profile.

### FR-KYC-005 Reject KYC

The system shall allow admin to reject KYC profile with reason.

### FR-KYC-006 Publish KYC Event

The system shall publish event when KYC is approved or rejected.

---

## 9.5 Wallet Service Requirements

### FR-WALLET-001 Create Wallet

The system shall create a default wallet after KYC approval.

### FR-WALLET-002 Create Ledger Account

The system shall request ledger-service to create linked ledger account.

### FR-WALLET-003 Get Wallet

The system shall allow customer to view wallet information.

### FR-WALLET-004 Get Wallet Balance

The system shall get wallet balance from ledger-service or ledger read model.

### FR-WALLET-005 Freeze Wallet

The system shall allow admin to freeze a wallet.

### FR-WALLET-006 Close Wallet

The system shall allow admin to close a wallet when balance is zero.

### FR-WALLET-007 Internal Transfer

The system shall allow one wallet to transfer money to another wallet.

### FR-WALLET-008 Transfer Idempotency

The system shall prevent duplicated transfer from same idempotency key.

---

## 9.6 Ledger Service Requirements

### FR-LEDGER-001 Create Ledger Account

The system shall create ledger account for wallet, platform, merchant, loan, and fee accounts.

### FR-LEDGER-002 Post Journal Entry

The system shall record a journal entry with debit and credit postings.

### FR-LEDGER-003 Validate Balanced Entry

The system shall reject journal entry when total debit does not equal total credit.

### FR-LEDGER-004 Get Account Balance

The system shall calculate account balance from postings.

### FR-LEDGER-005 Get Account Statement

The system shall return account statement for a date range.

### FR-LEDGER-006 Reverse Transaction

The system shall create reversal journal entry for an existing posted transaction.

### FR-LEDGER-007 Idempotent Posting

The system shall prevent duplicated journal posting for same idempotency key.

### FR-LEDGER-008 Publish Ledger Event

The system shall publish `ledger.transaction_posted.v1` after successful posting.

---

## 9.7 Payment Service Requirements

### FR-PAY-001 Initiate Payment

The system shall allow a customer to initiate payment.

### FR-PAY-002 Validate Idempotency

The system shall reject or return existing result for duplicated idempotency key.

### FR-PAY-003 Evaluate Risk

The system shall call risk-service before executing payment.

### FR-PAY-004 Route Payment

The system shall route payment to one of supported payment rails.

### FR-PAY-005 Execute Mock Provider Call

The system shall simulate provider success, failure, and timeout.

### FR-PAY-006 Handle Provider Result

The system shall update payment status according to provider result.

### FR-PAY-007 Post Ledger Transaction

The system shall call ledger-service after payment success.

### FR-PAY-008 Retry Failed Attempt

The system shall retry provider calls for retryable failure.

### FR-PAY-009 Refund Payment

The system shall allow refund of successful payment.

### FR-PAY-010 Reverse Ledger Transaction

The system shall request ledger reversal during refund or reversal.

### FR-PAY-011 Publish Payment Events

The system shall publish payment lifecycle events.

---

## 9.8 Risk Service Requirements

### FR-RISK-001 Evaluate Payment Risk

The system shall evaluate risk for payment request.

### FR-RISK-002 Evaluate Loan Risk

The system shall evaluate risk for loan application.

### FR-RISK-003 Rule-Based Scoring

The system shall calculate risk score using configurable rules.

### FR-RISK-004 Return Risk Decision

The system shall return APPROVE, REVIEW, or REJECT.

### FR-RISK-005 Store Risk Evaluation

The system shall store risk evaluation result for audit and review.

---

## 9.9 Loan Service Requirements

### FR-LOAN-001 Submit Loan Application

The system shall allow KYC-approved customer to submit loan application.

### FR-LOAN-002 Evaluate Credit Risk

The system shall call risk-service for loan risk evaluation.

### FR-LOAN-003 Approve Loan

The system shall allow admin to approve loan application.

### FR-LOAN-004 Reject Loan

The system shall allow admin to reject loan application.

### FR-LOAN-005 Fund Loan

The system shall support mock investor funding.

### FR-LOAN-006 Disburse Loan

The system shall disburse loan through payment and ledger services.

### FR-LOAN-007 Generate Repayment Schedule

The system shall generate repayment schedule after loan disbursement.

### FR-LOAN-008 Repay Installment

The system shall allow borrower to repay installment.

### FR-LOAN-009 Detect Overdue

The system shall mark unpaid installment as overdue after due date.

### FR-LOAN-010 Close Loan

The system shall close loan when all installments are paid.

---

## 9.10 Settlement Service Requirements

### FR-SETTLE-001 Create Settlement Batch

The system shall create settlement batch from successful payments.

### FR-SETTLE-002 Calculate Fee

The system shall calculate platform fee for each payment.

### FR-SETTLE-003 Calculate Net Amount

The system shall calculate net settlement amount.

### FR-SETTLE-004 Mark Settlement Completed

The system shall allow finance officer to mark settlement batch as completed.

### FR-SETTLE-005 Publish Settlement Event

The system shall publish event after settlement batch is created or completed.

---

## 9.11 Reconciliation Service Requirements

### FR-RECON-001 Import Bank Statement

The system shall allow finance officer to import mock bank statement CSV.

### FR-RECON-002 Normalize Statement Records

The system shall normalize statement records into internal format.

### FR-RECON-003 Run Matching

The system shall compare statement records with internal payment or ledger records.

### FR-RECON-004 Detect Missing Internal Record

The system shall detect external statement record without matching internal record.

### FR-RECON-005 Detect Missing External Record

The system shall detect internal record without matching external statement record.

### FR-RECON-006 Detect Amount Mismatch

The system shall detect same reference with different amount.

### FR-RECON-007 Resolve Mismatch

The system shall allow finance officer to mark mismatch as resolved with note.

---

## 9.12 Notification Service Requirements

### FR-NOTI-001 Consume Events

The system shall consume domain events from Kafka.

### FR-NOTI-002 Send Mock Email

The system shall send mock email notification.

### FR-NOTI-003 Send Mock SMS

The system should send mock SMS notification.

### FR-NOTI-004 Store Notification Log

The system shall store notification attempts and status.

---

## 9.13 Audit Service Requirements

### FR-AUDIT-001 Consume Critical Events

The system shall consume business-critical domain events.

### FR-AUDIT-002 Store Audit Log

The system shall store actor, action, resource, correlation ID, request ID, and timestamp.

### FR-AUDIT-003 Query Audit Log

The system shall allow admin or system operator to query audit log.

### FR-AUDIT-004 Immutability

The system shall not allow audit logs to be updated or deleted through normal API.

---

## 9.14 Report Service Requirements

### FR-REPORT-001 Payment Report

The system shall provide payment volume and payment status report.

### FR-REPORT-002 Wallet Report

The system shall provide wallet count and wallet balance summary.

### FR-REPORT-003 Loan Report

The system shall provide loan application, active loan, overdue loan, and repayment report.

### FR-REPORT-004 Settlement Report

The system shall provide settlement batch report.

### FR-REPORT-005 Reconciliation Report

The system shall provide mismatch summary report.

---

## 10. Non-Functional Requirements

### 10.1 Security

| ID          | Requirement                                             |
| ----------- | ------------------------------------------------------- |
| NFR-SEC-001 | Protected APIs must require valid access token.         |
| NFR-SEC-002 | Passwords must be hashed.                               |
| NFR-SEC-003 | Sensitive APIs must enforce role-based authorization.   |
| NFR-SEC-004 | Tokens must have expiration.                            |
| NFR-SEC-005 | Refresh tokens must be revocable.                       |
| NFR-SEC-006 | Sensitive logs must not contain raw password or secret. |

---

### 10.2 Reliability

| ID          | Requirement                                                      |
| ----------- | ---------------------------------------------------------------- |
| NFR-REL-001 | Financial write APIs must support idempotency.                   |
| NFR-REL-002 | Provider calls must use timeout.                                 |
| NFR-REL-003 | Retryable failures must support retry with backoff.              |
| NFR-REL-004 | Non-retryable failures must not be retried.                      |
| NFR-REL-005 | Failed events should be handled with retry or dead-letter topic. |

---

### 10.3 Consistency

| ID           | Requirement                                                                          |
| ------------ | ------------------------------------------------------------------------------------ |
| NFR-CONS-001 | Ledger posting must be strongly consistent inside ledger-service.                    |
| NFR-CONS-002 | Cross-service workflows may be eventually consistent.                                |
| NFR-CONS-003 | Each service must own its own database.                                              |
| NFR-CONS-004 | Services must not perform distributed database transaction across multiple services. |
| NFR-CONS-005 | Transactional outbox should be used for reliable event publishing.                   |

---

### 10.4 Observability

| ID          | Requirement                                                |
| ----------- | ---------------------------------------------------------- |
| NFR-OBS-001 | Every service must expose health check endpoint.           |
| NFR-OBS-002 | Every service must expose metrics endpoint.                |
| NFR-OBS-003 | Every service must include correlation ID in logs.         |
| NFR-OBS-004 | Payment and loan flows should support distributed tracing. |
| NFR-OBS-005 | Errors must include consistent error code.                 |

---

### 10.5 Performance

| ID           | Requirement                                                        |
| ------------ | ------------------------------------------------------------------ |
| NFR-PERF-001 | Common query APIs should respond under 500ms in local environment. |
| NFR-PERF-002 | Financial write APIs should respond under 2s in local environment. |
| NFR-PERF-003 | Batch jobs may run asynchronously.                                 |
| NFR-PERF-004 | Report APIs may use read model or summary table.                   |

---

### 10.6 Maintainability

| ID           | Requirement                                                  |
| ------------ | ------------------------------------------------------------ |
| NFR-MAIN-001 | Each service must have README.                               |
| NFR-MAIN-002 | Each service must have migration folder.                     |
| NFR-MAIN-003 | Each service must have API documentation.                    |
| NFR-MAIN-004 | Each service must have integration tests for critical flows. |
| NFR-MAIN-005 | Business rules must be documented.                           |
| NFR-MAIN-006 | Domain model should be separated from infrastructure code.   |

---

## 11. Main Business Flows

## 11.1 Customer Onboarding Flow

### Goal

A customer can register, submit KYC, get approved, and receive a default wallet.

### Flow

```txt
Customer registers
→ auth-service creates credential
→ user-service creates customer profile
→ customer submits KYC
→ kyc-service marks KYC as SUBMITTED
→ admin reviews KYC
→ admin approves KYC
→ kyc-service publishes kyc.approved.v1
→ wallet-service creates default wallet
→ ledger-service creates wallet ledger account
→ notification-service sends welcome notification
→ audit-service stores audit trail
```

### Success Criteria

* Customer can login.
* Customer profile exists.
* KYC status is APPROVED.
* Wallet exists.
* Linked ledger account exists.
* Audit log exists.

---

## 11.2 Wallet Transfer Flow

### Goal

Transfer money between two wallets using double-entry ledger posting.

### Flow

```txt
Customer requests transfer
→ wallet-service validates source wallet
→ wallet-service validates destination wallet
→ wallet-service checks balance from ledger-service
→ risk-service evaluates transfer
→ ledger-service posts balanced journal entry
→ wallet-service records transfer result
→ notification-service sends notification
→ audit-service stores audit trail
```

### Ledger Example

A transfers 100,000 VND to B.

| Account          |   Debit |  Credit |
| ---------------- | ------: | ------: |
| A Wallet Account | 100,000 |       0 |
| B Wallet Account |       0 | 100,000 |

### Success Criteria

* Source wallet balance decreases.
* Destination wallet balance increases.
* Ledger journal entry is balanced.
* Duplicate idempotency key does not duplicate transfer.

---

## 11.3 Payment Flow

### Goal

Customer can initiate payment, pass risk check, execute payment rail, and post ledger entry.

### Flow

```txt
Customer initiates payment
→ payment-service validates request
→ payment-service checks idempotency key
→ payment-service calls risk-service
→ risk-service returns APPROVE
→ payment-service routes to selected payment rail
→ mock provider returns success
→ payment-service updates status to SUCCEEDED
→ payment-service calls ledger-service
→ ledger-service posts journal entry
→ payment-service publishes payment.succeeded.v1
→ notification-service sends receipt
→ audit-service stores audit trail
```

### Failure Cases

* Risk rejected
* Provider timeout
* Provider failed
* Duplicate idempotency key
* Ledger posting failed
* Refund requested

---

## 11.4 Loan Flow

### Goal

Customer can apply for loan, get approved, receive disbursement, repay installments, and close loan.

### Flow

```txt
Borrower submits loan application
→ loan-service validates application
→ loan-service calls risk-service
→ risk-service returns credit score
→ admin approves loan
→ investor funds loan
→ loan-service disburses loan
→ payment-service executes disbursement
→ ledger-service posts loan disbursement
→ loan-service generates repayment schedule
→ borrower repays installment
→ payment-service processes repayment
→ ledger-service posts repayment
→ loan-service marks installment PAID
→ loan-service closes loan when all installments are paid
```

### Success Criteria

* Loan moves through expected states.
* Repayment schedule is generated.
* Installment can be paid.
* Overdue installment can be detected.
* Ledger contains disbursement and repayment entries.

---

## 11.5 Settlement Flow

### Goal

Finance officer can create settlement batch from successful payments.

### Flow

```txt
settlement-service collects successful payments
→ groups payments by merchant and settlement period
→ calculates gross amount
→ calculates platform fee
→ calculates net amount
→ creates settlement batch
→ finance officer reviews batch
→ settlement batch marked COMPLETED
→ settlement-service publishes settlement.completed.v1
```

### Success Criteria

* Only successful payments are included.
* Fee is calculated.
* Net amount is calculated.
* Batch status is updated.

---

## 11.6 Reconciliation Flow

### Goal

Finance officer can compare external bank statement with internal payment or ledger records.

### Flow

```txt
Finance officer uploads CSV statement
→ reconciliation-service stores statement file
→ reconciliation-service normalizes records
→ reconciliation-service fetches internal records
→ matching engine compares records
→ mismatches are created
→ finance officer resolves mismatch
→ audit-service stores resolution event
```

### Mismatch Types

* Missing internal record
* Missing external record
* Amount mismatch
* Duplicated transaction
* Currency mismatch
* Status mismatch

### Success Criteria

* Statement can be imported.
* Matching job can run.
* Mismatches can be detected.
* Mismatch can be resolved with note.

---

## 12. Data Ownership

### 12.1 Database Ownership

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

---

### 12.2 Data Access Rule

Services must not directly query or mutate another service’s database.

Correct:

```txt
payment-service → ledger-service API
payment-service → risk-service API
loan-service → payment-service API
loan-service → ledger-service API
```

Incorrect:

```txt
payment-service → direct query ledger_db
loan-service → direct query payment_db
wallet-service → direct update ledger_db
```

---

## 13. Event Catalog

### 13.1 Core Events

| Event                               | Publisher              | Consumers                                                               |
| ----------------------------------- | ---------------------- | ----------------------------------------------------------------------- |
| user.registered.v1                  | auth-service           | user-service, audit-service                                             |
| kyc.submitted.v1                    | kyc-service            | audit-service                                                           |
| kyc.approved.v1                     | kyc-service            | wallet-service, notification-service, audit-service                     |
| wallet.created.v1                   | wallet-service         | notification-service, audit-service                                     |
| ledger.account_created.v1           | ledger-service         | audit-service                                                           |
| ledger.transaction_posted.v1        | ledger-service         | wallet-service, report-service, audit-service                           |
| payment.initiated.v1                | payment-service        | audit-service                                                           |
| payment.succeeded.v1                | payment-service        | notification-service, settlement-service, report-service, audit-service |
| payment.failed.v1                   | payment-service        | notification-service, audit-service                                     |
| payment.refunded.v1                 | payment-service        | notification-service, report-service, audit-service                     |
| loan.submitted.v1                   | loan-service           | risk-service, audit-service                                             |
| loan.approved.v1                    | loan-service           | notification-service, audit-service                                     |
| loan.disbursed.v1                   | loan-service           | notification-service, report-service, audit-service                     |
| repayment.received.v1               | loan-service           | report-service, audit-service                                           |
| settlement.batch_created.v1         | settlement-service     | audit-service, report-service                                           |
| reconciliation.mismatch_detected.v1 | reconciliation-service | notification-service, audit-service                                     |
| reconciliation.mismatch_resolved.v1 | reconciliation-service | audit-service                                                           |

---

### 13.2 Event Requirements

Every event should include:

```json
{
  "eventId": "uuid",
  "eventType": "payment.succeeded.v1",
  "aggregateId": "payment-id",
  "aggregateType": "Payment",
  "occurredAt": "2026-06-18T00:00:00Z",
  "correlationId": "correlation-id",
  "causationId": "causation-id",
  "producer": "fintech-payment-service",
  "payload": {}
}
```

---

## 14. API Requirements

### 14.1 API Style

The platform shall use REST APIs for portfolio implementation.

Optional future enhancement:

* gRPC for internal service-to-service communication
* AsyncAPI for Kafka events
* OpenAPI for REST contracts

---

### 14.2 Common API Headers

| Header           | Required                      | Description                   |
| ---------------- | ----------------------------- | ----------------------------- |
| Authorization    | Yes for protected APIs        | Bearer token                  |
| X-Correlation-Id | Recommended                   | Trace request across services |
| Idempotency-Key  | Required for financial writes | Prevent duplicate processing  |
| Content-Type     | Yes                           | `application/json`            |

---

### 14.3 Common Response Format

Success:

```json
{
  "success": true,
  "data": {},
  "error": null,
  "correlationId": "..."
}
```

Error:

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "PAYMENT_RISK_REJECTED",
    "message": "Payment was rejected by risk engine"
  },
  "correlationId": "..."
}
```

---

## 15. Error Code Categories

| Prefix     | Category                         |
| ---------- | -------------------------------- |
| AUTH       | Authentication and authorization |
| USER       | User profile                     |
| KYC        | KYC workflow                     |
| WALLET     | Wallet operation                 |
| LEDGER     | Ledger posting                   |
| PAYMENT    | Payment processing               |
| RISK       | Risk evaluation                  |
| LOAN       | Loan lifecycle                   |
| SETTLEMENT | Settlement                       |
| RECON      | Reconciliation                   |
| NOTI       | Notification                     |
| AUDIT      | Audit                            |
| REPORT     | Report                           |
| SYS        | System/internal                  |

Examples:

```txt
AUTH_INVALID_CREDENTIALS
KYC_NOT_APPROVED
WALLET_FROZEN
LEDGER_UNBALANCED_ENTRY
PAYMENT_DUPLICATE_REQUEST
RISK_REJECTED
LOAN_INVALID_STATE
RECON_AMOUNT_MISMATCH
SYS_INTERNAL_ERROR
```

---

## 16. State Machines

### 16.1 KYC State Machine

```txt
PENDING
→ SUBMITTED
→ UNDER_REVIEW
→ APPROVED

PENDING
→ SUBMITTED
→ UNDER_REVIEW
→ REJECTED
```

---

### 16.2 Wallet State Machine

```txt
ACTIVE
→ FROZEN
→ ACTIVE

ACTIVE
→ CLOSED
```

---

### 16.3 Payment State Machine

```txt
INITIATED
→ RISK_CHECKING
→ RISK_APPROVED
→ PROCESSING
→ SUCCEEDED

INITIATED
→ RISK_CHECKING
→ RISK_REJECTED
→ FAILED

PROCESSING
→ FAILED

SUCCEEDED
→ REFUNDED

SUCCEEDED
→ REVERSED
```

---

### 16.4 Loan State Machine

```txt
DRAFT
→ SUBMITTED
→ UNDER_REVIEW
→ APPROVED
→ FUNDED
→ DISBURSED
→ ACTIVE
→ CLOSED
```

Alternative paths:

```txt
UNDER_REVIEW → REJECTED
ACTIVE → OVERDUE
OVERDUE → ACTIVE
OVERDUE → DEFAULTED
```

---

### 16.5 Settlement State Machine

```txt
DRAFT
→ CREATED
→ REVIEWED
→ COMPLETED
```

Alternative:

```txt
CREATED → CANCELLED
```

---

### 16.6 Reconciliation State Machine

```txt
CREATED
→ RUNNING
→ COMPLETED
```

Alternative:

```txt
RUNNING → FAILED
COMPLETED → RESOLVED
```

---

## 17. Acceptance Criteria

### 17.1 Platform Acceptance Criteria

The platform is considered complete for portfolio version when:

1. The full system can run locally using Docker Compose.
2. User can register and login.
3. Customer can submit KYC.
4. Admin can approve KYC.
5. Approved KYC creates wallet.
6. Wallet is linked to ledger account.
7. Wallet transfer creates balanced ledger transaction.
8. Duplicate transfer request does not duplicate ledger posting.
9. Payment can be initiated, risk checked, processed, and posted to ledger.
10. Payment refund creates reversal transaction.
11. Loan can be submitted, risk scored, approved, disbursed, and repaid.
12. Repayment schedule is generated.
13. Overdue installment can be detected.
14. Settlement batch can be generated from successful payments.
15. Bank statement CSV can be imported.
16. Reconciliation can detect missing internal record.
17. Reconciliation can detect missing external record.
18. Reconciliation can detect amount mismatch.
19. Audit logs are generated for critical operations.
20. Reports show payment, loan, settlement, and reconciliation summaries.
21. Logs contain correlation ID.
22. Services expose health check endpoint.
23. Critical APIs are documented.
24. Demo script is available.

---

## 18. MVP Scope

### 18.1 MVP Services

The MVP must include:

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
```

---

### 18.2 MVP Flows

The MVP must support:

1. Register and login.
2. Submit and approve KYC.
3. Create wallet after KYC approval.
4. Create ledger account.
5. Post double-entry transaction.
6. Wallet transfer.
7. Payment initiation and success.
8. Payment refund.
9. Loan application.
10. Loan approval.
11. Loan disbursement.
12. Loan repayment.

---

### 18.3 Post-MVP Services

Post-MVP services:

```txt
fintech-settlement-service
fintech-reconciliation-service
fintech-notification-service
fintech-audit-service
fintech-report-service
```

These services are still important for portfolio quality but can be simplified if time is limited.

---

## 19. Recommended Implementation Order

### Phase 1 — Foundation

1. Documentation structure.
2. Local Docker Compose.
3. Common Java library.
4. API response/error format.
5. Correlation ID middleware.

### Phase 2 — Identity and Onboarding

1. API Gateway.
2. Auth Service.
3. User Service.
4. KYC Service.

### Phase 3 — Wallet and Ledger

1. Ledger Service.
2. Wallet Service.
3. KYC approved event.
4. Wallet creation.
5. Ledger account creation.
6. Internal transfer.

### Phase 4 — Payment

1. Payment Service.
2. Risk check.
3. Payment rail routing.
4. Provider mock.
5. Ledger posting.
6. Refund and reversal.

### Phase 5 — Lending

1. Loan Service.
2. Credit scoring.
3. Loan approval.
4. Loan funding.
5. Loan disbursement.
6. Repayment schedule.
7. Overdue detection.

### Phase 6 — Operations

1. Settlement Service.
2. Reconciliation Service.
3. Notification Service.
4. Audit Service.
5. Report Service.

### Phase 7 — Hardening

1. Integration tests.
2. Observability.
3. Docker Compose full system.
4. Demo script.
5. Portfolio documentation.

---

## 20. Risks and Mitigations

| Risk                                | Impact | Mitigation                                                |
| ----------------------------------- | ------ | --------------------------------------------------------- |
| Too many services for 2 months      | High   | Prioritize ledger, wallet, payment, loan                  |
| Domain complexity too high          | High   | Document each flow before coding                          |
| Microservice orchestration overhead | Medium | Use Docker Compose and simple REST first                  |
| Event-driven complexity             | Medium | Start with synchronous REST, add Kafka for key events     |
| Inconsistent data between services  | High   | Use idempotency and transactional outbox                  |
| Ledger design mistake               | High   | Implement ledger early and test heavily                   |
| Time shortage                       | High   | Keep settlement/reconciliation simplified                 |
| Overengineering                     | Medium | Build portfolio-level realistic simulation, not full bank |

---

## 21. Demo Scenario

The final demo should show:

```txt
1. Register customer
2. Login
3. Submit KYC
4. Admin approves KYC
5. Wallet is created
6. Ledger account is created
7. Customer top-ups mock balance
8. Customer transfers money to another wallet
9. Ledger shows balanced postings
10. Customer initiates payment
11. Risk service approves payment
12. Payment succeeds
13. Ledger posts payment movement
14. Customer requests refund
15. Ledger posts reversal
16. Customer applies for loan
17. Risk service scores loan
18. Admin approves loan
19. Loan is disbursed
20. Repayment schedule is generated
21. Customer repays installment
22. Settlement batch is generated
23. Bank statement CSV is imported
24. Reconciliation detects mismatch
25. Audit log shows full trace
```

---

## 22. Glossary

| Term           | Meaning                                                              |
| -------------- | -------------------------------------------------------------------- |
| Ledger         | Financial source of truth that records debit and credit postings     |
| Double-entry   | Accounting method where every transaction has equal debit and credit |
| Journal Entry  | A complete financial transaction in the ledger                       |
| Posting        | A debit or credit line inside a journal entry                        |
| Wallet         | Customer-facing container linked to ledger account                   |
| Payment        | Request to move money                                                |
| Payment Rail   | Route used to execute payment                                        |
| Settlement     | Final calculation of payable or receivable amounts                   |
| Reconciliation | Matching internal financial records with external statement          |
| KYC            | Know Your Customer identity verification process                     |
| Risk Score     | Score used to determine risk level                                   |
| Loan           | Credit product repaid over time                                      |
| Installment    | One scheduled repayment                                              |
| Overdue        | Payment that is past due                                             |
| Idempotency    | Technique to prevent duplicated processing                           |
| Outbox         | Pattern for reliable event publishing after DB transaction           |
| Correlation ID | ID used to trace request across services                             |

---

## 23. Open Questions

| ID    | Question                                                           | Status |
| ----- | ------------------------------------------------------------------ | ------ |
| Q-001 | Should internal service communication use REST only or gRPC later? | Open   |
| Q-002 | Should event schemas be JSON or Avro?                              | Open   |
| Q-003 | Should report-service use read replicas or event projections?      | Open   |
| Q-004 | Should wallet-service store cached balance read model?             | Open   |
| Q-005 | Should loan interest be flat interest or reducing balance?         | Open   |
| Q-006 | Should settlement be merchant-based or rail-based?                 | Open   |

---

## 24. Appendix — Portfolio Summary

This project can be described as:

> A Java/Spring Boot microservice-based FinTech Core Platform simulating wallet, ledger, payment, lending, settlement, and reconciliation workflows. The system uses double-entry accounting, idempotency, Kafka event-driven communication, transactional outbox, audit logging, distributed tracing, and database-per-service architecture to model realistic financial operations.

---

## 25. Appendix — CV Bullet Draft

```txt
Built a Java/Spring Boot microservice-based FinTech Core Platform simulating wallet, double-entry ledger, payment processing, lending, settlement, and reconciliation workflows. Implemented idempotent financial operations, audit trail, transactional outbox, Kafka domain events, risk evaluation, loan lifecycle state machine, repayment schedule, payment refund/reversal, and reconciliation mismatch detection.
```
