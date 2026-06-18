Đúng hướng. Với 2 tháng, mỗi ngày 2–3 tiếng, mình khuyên bạn **không cố build full production banking platform**, mà build một bản **FinTech Core Platform có luồng end-to-end đủ sâu**:

```txt
User/KYC → Wallet → Ledger → Payment → Risk → Loan → Settlement → Reconciliation → Report/Audit
```

Mục tiêu không phải “nhiều service cho oai”, mà là chứng minh với nhà tuyển dụng rằng bạn hiểu:

* tiền trong hệ thống được ghi nhận bằng **double-entry ledger**
* payment không chỉ là `transfer money`, mà có **authorization, posting, settlement, reconciliation**
* microservice tài chính cần **idempotency, audit trail, outbox, saga, eventual consistency**
* banking/fintech có các khái niệm như **KYC, AML, risk scoring, repayment schedule, overdue, chargeback/refund/reversal**

Một số nền tảng mình dùng để thiết kế roadmap này: Modern Treasury giải thích double-entry ledger là cách cần thiết để đảm bảo tính nhất quán, minh bạch và đúng đắn trong wallet app; Stripe công khai cách họ dùng Ledger để track và validate money movement; Spring Authorization Server hỗ trợ OAuth 2.1 / OpenID Connect; Spring Boot Actuator/Micrometer hỗ trợ observability; Spring Cloud Gateway phù hợp làm API Gateway; GitHub Projects phù hợp để quản lý issue/roadmap. ([Modern Treasury][1])

---

# 1. Điều chỉnh scope cho 2 tháng

Danh sách repo ban đầu của bạn:

```txt
your-org/
├── fintech-contracts
├── fintech-common-go
├── fintech-local-dev
├── fintech-infra
├── fintech-docs
│
├── fintech-api-gateway
├── fintech-auth-service
├── fintech-user-service
├── fintech-kyc-service
├── fintech-wallet-service
├── fintech-ledger-service
├── fintech-payment-service
├── fintech-loan-service
├── fintech-risk-service
├── fintech-settlement-service
├── fintech-reconciliation-service
├── fintech-notification-service
├── fintech-audit-service
└── fintech-report-service
```

Sau khi đổi sang Java/Spring Boot, mình khuyên đổi thành:

```txt
your-org/
├── fintech-contracts
├── fintech-common-java
├── fintech-local-dev
├── fintech-infra
├── fintech-docs
│
├── fintech-api-gateway
├── fintech-auth-service
├── fintech-user-service
├── fintech-kyc-service
├── fintech-wallet-service
├── fintech-ledger-service
├── fintech-payment-service
├── fintech-risk-service
├── fintech-loan-service
├── fintech-settlement-service
├── fintech-reconciliation-service
├── fintech-notification-service
├── fintech-audit-service
└── fintech-report-service
```

Trong 2 tháng, nên chia thành 3 cấp:

## Cấp 1 — Bắt buộc phải làm sâu

```txt
fintech-auth-service
fintech-user-service
fintech-wallet-service
fintech-ledger-service
fintech-payment-service
fintech-risk-service
fintech-loan-service
```

Đây là phần tạo ấn tượng nhất.

## Cấp 2 — Làm vừa đủ nhưng phải có luồng

```txt
fintech-settlement-service
fintech-reconciliation-service
fintech-notification-service
fintech-audit-service
fintech-report-service
```

Không cần quá phức tạp, nhưng phải chứng minh bạn hiểu nghiệp vụ.

## Cấp 3 — Hạ tầng và tài liệu

```txt
fintech-contracts
fintech-common-java
fintech-local-dev
fintech-infra
fintech-docs
fintech-api-gateway
```

Đây là phần giúp project nhìn professional.

---

# 2. Tech stack Java/Spring Boot khuyến nghị

```txt
Java 21
Spring Boot 3.x
Spring Web
Spring Security
Spring Authorization Server
Spring Cloud Gateway
Spring Data JPA
Spring Data Redis
Spring Kafka
Spring Cloud OpenFeign hoặc RestClient
PostgreSQL
Redis
Kafka
Flyway
Docker Compose
Testcontainers
OpenAPI / Swagger
Micrometer + Actuator
OpenTelemetry
Prometheus
Grafana
Jaeger
Resilience4j
```

Spring Cloud Gateway được thiết kế để route API và xử lý cross-cutting concerns như security, monitoring/metrics và resiliency. Spring Kafka có hỗ trợ transaction/exactly-once semantics cho chuỗi read → process → write trong phạm vi Kafka transaction. Resilience4j cung cấp circuit breaker, retry, rate limiter và bulkhead, rất hợp với payment/risk/ledger call chain. ([Home][2])

---

# 3. Cách lưu tài liệu

Bạn nên có repo riêng:

```txt
fintech-docs/
├── README.md
│
├── 00-overview/
│   ├── project-vision.md
│   ├── domain-map.md
│   ├── service-map.md
│   └── glossary.md
│
├── 01-srs/
│   ├── srs-platform.md
│   ├── srs-auth-service.md
│   ├── srs-wallet-service.md
│   ├── srs-ledger-service.md
│   ├── srs-payment-service.md
│   ├── srs-loan-service.md
│   ├── srs-risk-service.md
│   ├── srs-settlement-service.md
│   └── srs-reconciliation-service.md
│
├── 02-domain-flows/
│   ├── wallet-topup-flow.md
│   ├── p2p-transfer-flow.md
│   ├── payment-flow.md
│   ├── loan-lifecycle.md
│   ├── repayment-flow.md
│   ├── settlement-flow.md
│   └── reconciliation-flow.md
│
├── 03-architecture/
│   ├── c4-context.md
│   ├── c4-container.md
│   ├── service-boundaries.md
│   ├── database-per-service.md
│   ├── event-driven-design.md
│   └── security-architecture.md
│
├── 04-adr/
│   ├── 0001-use-polyrepo.md
│   ├── 0002-use-spring-boot.md
│   ├── 0003-use-database-per-service.md
│   ├── 0004-use-double-entry-ledger.md
│   ├── 0005-use-transactional-outbox.md
│   └── 0006-use-event-driven-communication.md
│
├── 05-api-contracts/
│   ├── api-gateway-openapi.md
│   ├── wallet-api.md
│   ├── ledger-api.md
│   ├── payment-api.md
│   ├── loan-api.md
│   └── event-catalog.md
│
├── 06-task-breakdown/
│   ├── roadmap-60-days.md
│   ├── week-01-foundation.md
│   ├── week-02-auth-user-kyc.md
│   ├── week-03-wallet-ledger.md
│   ├── week-04-payment.md
│   ├── week-05-loan-risk.md
│   ├── week-06-settlement-reconciliation.md
│   ├── week-07-observability-hardening.md
│   └── week-08-demo-polish.md
│
└── 07-runbooks/
    ├── local-runbook.md
    ├── migration-runbook.md
    ├── incident-runbook.md
    └── demo-script.md
```

Dùng **GitHub Projects** để break task theo board `Backlog → Ready → In Progress → Review → Done`, vì GitHub Projects hỗ trợ table, board, roadmap, issue và PR tracking. Với quyết định kiến trúc, dùng **ADR** vì ADR ghi lại quyết định, context và consequence — rất hữu ích để project nhìn giống dự án thật. ([GitHub Docs][3])

---

# 4. SRS Platform bản nền

Dưới đây là bản SRS bạn có thể copy vào `fintech-docs/01-srs/srs-platform.md`.

# Software Requirements Specification — FinTech Core Banking Simulation Platform

## 1. Project Name

FinTech Core Platform

## 2. Objective

Build a microservice-based financial platform that simulates core FinTech and banking workflows, including user onboarding, KYC, wallet management, double-entry ledger, payments, risk evaluation, lending, settlement, reconciliation, notifications, audit logging, and reporting.

The system is designed for learning and portfolio demonstration. It is not intended for real-money production use.

## 3. Business Problems

The platform solves the following simulated business problems:

1. A customer can register, pass KYC, create wallets, and perform money movement.
2. The platform must record all money movement using double-entry ledger principles.
3. The platform must support internal wallet transfer, payment initiation, refund, and reversal.
4. The platform must evaluate risk before sensitive financial operations.
5. The platform must support a simplified loan lifecycle from application to repayment.
6. The platform must reconcile internal ledger records with external bank statements.
7. The platform must provide auditability for every business-critical action.

## 4. Stakeholders

* Customer
* Merchant
* Borrower
* Investor
* Customer Support
* Risk Officer
* Finance/Ops Officer
* System Admin
* External Payment Rail Provider
* External Bank Statement Provider

## 5. System Scope

### In Scope

* User registration and authentication
* Role-based access control
* KYC state machine
* Wallet creation and management
* Double-entry ledger
* Internal transfer
* Payment initiation and payment routing
* Payment refund and reversal
* Risk rule evaluation
* Loan application, approval, funding, disbursement, repayment
* Settlement batch generation
* Bank statement import
* Reconciliation mismatch detection
* Notification through mock email/SMS/webhook
* Audit trail
* Operational reporting

### Out of Scope

* Real bank integration
* Real card network integration
* Real eKYC vendor integration
* Real AML screening provider
* Real credit bureau integration
* Real PCI-compliant card storage
* Real production-grade treasury management

## 6. Core Domain Concepts

### User

A person or organization using the platform.

### KYC Profile

A customer verification profile with states such as PENDING, UNDER_REVIEW, APPROVED, and REJECTED.

### Wallet

A financial container owned by a user. A wallet does not own the source of truth balance. Balance is derived from ledger entries.

### Account

A ledger account used to classify money movement.

### Journal Entry

A financial transaction containing at least two postings. Total debits must equal total credits.

### Posting

A debit or credit line inside a journal entry.

### Payment

A request to move money through a payment rail.

### Payment Rail

A route used to process payment, such as internal transfer, mock bank transfer, mock card network, or mock QR payment.

### Risk Decision

A decision generated by the risk service: APPROVE, REVIEW, or REJECT.

### Loan

A credit product with lifecycle states from application to repayment and closure.

### Settlement

The process of grouping completed transactions and calculating payable/receivable amounts.

### Reconciliation

The process of comparing internal ledger/payment records against external statement records.

## 7. Service List

### fintech-api-gateway

Routes client requests to backend services and applies cross-cutting concerns such as authentication, rate limiting, request logging, and correlation ID propagation.

### fintech-auth-service

Handles OAuth2/OIDC login, token issuance, refresh token, user session, and role-based access.

### fintech-user-service

Manages customer profile, personal information, user status, and customer type.

### fintech-kyc-service

Manages KYC document submission, review workflow, and KYC approval/rejection.

### fintech-wallet-service

Manages wallets, wallet status, and wallet-level operations. Delegates all money movement posting to ledger-service.

### fintech-ledger-service

The financial source of truth. Records all money movement using double-entry accounting rules.

### fintech-payment-service

Handles payment initiation, routing, provider callback, retry, refund, and reversal.

### fintech-risk-service

Evaluates fraud and credit risk using rule-based scoring.

### fintech-loan-service

Manages loan application, approval, funding, disbursement, repayment schedule, overdue detection, and closure.

### fintech-settlement-service

Generates settlement batches from completed payments and calculates platform fees.

### fintech-reconciliation-service

Imports external statement files and compares them with internal records to detect missing, duplicated, or mismatched transactions.

### fintech-notification-service

Consumes business events and sends mock notifications.

### fintech-audit-service

Consumes important domain events and stores immutable audit logs.

### fintech-report-service

Provides operational reports for payments, wallet balances, loan status, settlement, and reconciliation.

## 8. Functional Requirements

### FR-001 User Registration

The system shall allow a customer to register an account using email and password.

### FR-002 Authentication

The system shall issue access and refresh tokens after successful login.

### FR-003 KYC Submission

The system shall allow a customer to submit KYC information and mock identity documents.

### FR-004 KYC Review

The system shall allow an admin to approve or reject a KYC profile.

### FR-005 Wallet Creation

The system shall create a default VND wallet after KYC approval.

### FR-006 Ledger Account Creation

The system shall create ledger accounts linked to the wallet.

### FR-007 Internal Transfer

The system shall allow one wallet to transfer money to another wallet.

### FR-008 Double-Entry Posting

The system shall reject any ledger transaction where total debit does not equal total credit.

### FR-009 Idempotency

The system shall prevent duplicate financial operations when the same idempotency key is submitted more than once.

### FR-010 Payment Initiation

The system shall allow a customer to initiate a payment using a selected payment method.

### FR-011 Risk Evaluation

The system shall evaluate payment and loan requests before execution.

### FR-012 Payment Routing

The system shall route payment to internal transfer, mock bank, mock card, or mock QR rail.

### FR-013 Payment Retry

The system shall retry failed or timed-out provider calls using retry policy.

### FR-014 Payment Refund

The system shall allow refund of a successful payment.

### FR-015 Loan Application

The system shall allow a borrower to submit a loan application.

### FR-016 Credit Scoring

The system shall calculate a rule-based credit score for a loan application.

### FR-017 Loan Approval

The system shall allow approval or rejection of a loan application.

### FR-018 Loan Disbursement

The system shall disburse approved loans through payment and ledger services.

### FR-019 Repayment Schedule

The system shall generate repayment installments for an approved loan.

### FR-020 Loan Repayment

The system shall record borrower repayments and update loan state.

### FR-021 Overdue Detection

The system shall mark installments as overdue when repayment is late.

### FR-022 Settlement Batch

The system shall create settlement batches for completed payments.

### FR-023 Reconciliation Import

The system shall import mock bank statement CSV files.

### FR-024 Reconciliation Matching

The system shall compare external statement records with internal ledger/payment records.

### FR-025 Audit Logging

The system shall record all financial state transitions and sensitive actions.

### FR-026 Reporting

The system shall provide reports for payment volume, wallet balance, loan status, settlement results, and reconciliation mismatches.

## 9. Non-Functional Requirements

### NFR-001 Security

All protected APIs must require authentication.

### NFR-002 Authorization

Admin, customer, risk officer, and finance officer permissions must be separated.

### NFR-003 Auditability

Every financial operation must be traceable using correlation ID, request ID, actor ID, and transaction ID.

### NFR-004 Consistency

Ledger posting must be strongly consistent within ledger-service.

### NFR-005 Eventual Consistency

Cross-service workflows may use eventual consistency through domain events.

### NFR-006 Idempotency

Financial write APIs must support idempotency keys.

### NFR-007 Observability

Every service must expose health check, metrics, logs, and traces.

### NFR-008 Resilience

External provider calls must use timeout, retry, and circuit breaker.

### NFR-009 Data Ownership

Each service owns its own database. Other services must not directly query its database.

### NFR-010 Documentation

Each service must include README, API contract, migration guide, local run guide, and domain notes.

## 10. Main Business Flows

### Flow 1 — Customer Onboarding

Register user → verify email → submit KYC → admin review → approve KYC → create wallet → create ledger accounts.

### Flow 2 — Wallet Transfer

Customer requests transfer → wallet-service validates wallet → risk-service evaluates → ledger-service posts double-entry transaction → notification-service sends event.

### Flow 3 — Payment

Customer initiates payment → payment-service validates idempotency → risk-service evaluates → payment-service routes rail → ledger-service posts transaction → payment event published.

### Flow 4 — Loan

Borrower applies → loan-service validates → risk-service scores → admin approves → investor funds → loan disbursed → repayment schedule generated → borrower repays → loan closed.

### Flow 5 — Settlement

Completed payments collected → settlement batch generated → platform fee calculated → merchant receivable calculated → ledger settlement entries posted.

### Flow 6 — Reconciliation

Bank statement imported → records normalized → internal records fetched → matching engine compares → mismatches detected → finance officer resolves mismatch.

## 11. Acceptance Criteria

1. A user can register, login, complete mock KYC, and receive a wallet.
2. A wallet transfer creates balanced ledger entries.
3. Duplicate requests with the same idempotency key do not create duplicate ledger transactions.
4. A payment can move through INITIATED, RISK_APPROVED, PROCESSING, SUCCEEDED, FAILED, REFUNDED.
5. A loan can move through SUBMITTED, UNDER_REVIEW, APPROVED, FUNDED, DISBURSED, ACTIVE, OVERDUE, CLOSED.
6. A settlement batch can be generated from successful payments.
7. A reconciliation job can detect at least three mismatch types: missing internal record, missing external record, amount mismatch.
8. Audit service can show who did what, when, and through which correlation ID.
9. The whole system can be started locally using Docker Compose.
10. API documentation and demo script are available.

---

# 5. Domain knowledge cần build trong 2 tháng

Bạn nên chia knowledge theo 7 nhóm.

## 5.1. Money Movement

Cần hiểu:

```txt
money movement
source of funds
destination of funds
authorization
capture
clearing
settlement
refund
reversal
chargeback
```

Trong project:

```txt
payment-service
settlement-service
reconciliation-service
```

## 5.2. Ledger / Accounting

Cần hiểu:

```txt
double-entry accounting
debit
credit
journal entry
posting
chart of accounts
balance
available balance
pending balance
reversal
audit trail
```

Modern Treasury nêu rõ với wallet app, hệ thống nên model money flow bằng account/transaction, phân loại account debit-normal/credit-normal, enforce double-entry và đảm bảo tổng debit bằng tổng credit. ([Modern Treasury][1])

## 5.3. Wallet

Cần hiểu:

```txt
wallet account
available balance
hold balance
freeze wallet
top-up
withdraw
internal transfer
```

Rule quan trọng:

```txt
wallet-service không phải source of truth của balance.
ledger-service mới là source of truth.
```

## 5.4. KYC / AML / Risk

Cần hiểu:

```txt
Know Your Customer
Customer Due Diligence
risk-based approach
identity verification
document verification
fraud rule
velocity check
blacklist
risk score
```

FATF guidance về digital identity nhấn mạnh việc dùng digital ID trong customer due diligence và áp dụng risk-based approach cho nhận diện/xác minh khách hàng. ([FATF][4])

## 5.5. Lending

Cần hiểu:

```txt
borrower
investor
principal
interest
term
installment
repayment schedule
overdue
default
collection
credit score
```

Trong project:

```txt
loan-service
risk-service
ledger-service
payment-service
```

## 5.6. Settlement

Cần hiểu:

```txt
T+0
T+1
merchant receivable
platform fee
settlement batch
net settlement
gross settlement
```

## 5.7. Reconciliation

Cần hiểu:

```txt
internal ledger
external statement
matching key
amount mismatch
missing transaction
duplicated transaction
manual resolution
```

Stripe mô tả reconciliation là việc match payment, invoice, credit note và ledger record để đảm bảo số liệu chính xác. ([Stripe Dev][5])

---

# 6. Service boundary cho phiên bản 2 tháng

## `fintech-auth-service`

Trách nhiệm:

```txt
register credential
login
refresh token
logout
role permission
```

Không làm:

```txt
customer profile chi tiết
KYC document
wallet
```

## `fintech-user-service`

Trách nhiệm:

```txt
customer profile
customer type
customer status
```

## `fintech-kyc-service`

Trách nhiệm:

```txt
submit KYC
review KYC
approve/reject KYC
publish KycApproved event
```

## `fintech-wallet-service`

Trách nhiệm:

```txt
create wallet
freeze wallet
close wallet
request transfer
query wallet summary
```

Không tự update balance.

## `fintech-ledger-service`

Trách nhiệm:

```txt
create ledger account
post journal entry
validate debit = credit
get balance
get statement
reverse transaction
```

Đây là service quan trọng nhất.

## `fintech-payment-service`

Trách nhiệm:

```txt
initiate payment
route payment
handle provider result
retry payment
refund payment
reverse payment
```

## `fintech-risk-service`

Trách nhiệm:

```txt
evaluate payment risk
evaluate loan risk
velocity check
rule engine
risk decision
```

## `fintech-loan-service`

Trách nhiệm:

```txt
apply loan
approve/reject loan
fund loan
disburse loan
generate repayment schedule
repay installment
detect overdue
```

## `fintech-settlement-service`

Trách nhiệm:

```txt
collect successful payments
create settlement batch
calculate fee
calculate merchant receivable
mark settled
```

## `fintech-reconciliation-service`

Trách nhiệm:

```txt
import bank statement
normalize records
match with internal records
detect mismatch
resolve mismatch
```

---

# 7. Roadmap 60 ngày

Mỗi ngày 2–3 tiếng. Mình chia theo output cụ thể.

## Tuần 1 — Foundation, docs, architecture

| Day | Việc cần làm                           | Output                                                     |
| --- | -------------------------------------- | ---------------------------------------------------------- |
| 1   | Tạo GitHub organization/repo skeleton  | Tất cả repo rỗng + README                                  |
| 2   | Tạo `fintech-docs` structure           | `project-vision.md`, `domain-map.md`                       |
| 3   | Viết SRS platform                      | `srs-platform.md`                                          |
| 4   | Viết service boundary                  | `service-boundaries.md`                                    |
| 5   | Viết ADR 0001–0004                     | polyrepo, Spring Boot, DB per service, double-entry ledger |
| 6   | Tạo `fintech-local-dev` Docker Compose | Done: PostgreSQL, Redis, Kafka, Kafka UI, Jaeger, service DB init, healthcheck script |
| 7   | Tạo `fintech-common-java`              | Done: common error, response, correlation ID filter/MDC, logging helpers, tests |

Kết quả tuần 1:

```txt
Có repo chuẩn
Có docs chuẩn
Có local infra chạy được
Có common lib ban đầu
```

---

## Tuần 2 — API Gateway, Auth, User, KYC

| Day | Việc cần làm                                         | Output                                     |
| --- | ---------------------------------------------------- | ------------------------------------------ |
| 8   | Dựng `fintech-api-gateway` bằng Spring Cloud Gateway | Route `/api/**`                            |
| 9   | Dựng `fintech-auth-service`                          | Login/register basic                       |
| 10  | Thêm JWT/OAuth2 flow                                 | Access token + refresh token               |
| 11  | Dựng `fintech-user-service`                          | Customer profile CRUD                      |
| 12  | Dựng `fintech-kyc-service`                           | KYC submit API                             |
| 13  | KYC state machine                                    | PENDING → UNDER_REVIEW → APPROVED/REJECTED |
| 14  | Event `KycApproved`                                  | Khi approve thì publish event              |

Kết quả tuần 2:

```txt
User có thể register/login
User submit KYC
Admin approve KYC
KYC approved event được publish
```

---

## Tuần 3 — Wallet + Ledger Core

| Day | Việc cần làm                        | Output                                           |
| --- | ----------------------------------- | ------------------------------------------------ |
| 15  | Dựng `fintech-ledger-service`       | Account, Journal, Posting entity                 |
| 16  | Thiết kế DB ledger                  | `ledger_accounts`, `journal_entries`, `postings` |
| 17  | Implement post transaction          | Validate debit = credit                          |
| 18  | Implement get balance               | Balance = sum credit - sum debit                 |
| 19  | Implement idempotency key           | Duplicate request không post 2 lần               |
| 20  | Dựng `fintech-wallet-service`       | Wallet entity + create wallet                    |
| 21  | Consume `KycApproved` để tạo wallet | User approved có default wallet                  |

Kết quả tuần 3:

```txt
KYC approved → tạo wallet → tạo ledger account
Ledger có thể post balanced transaction
Balance tính từ ledger postings
```

Đây là tuần quan trọng nhất.

---

## Tuần 4 — Transfer + Payment Switch

| Day | Việc cần làm                       | Output                                    |
| --- | ---------------------------------- | ----------------------------------------- |
| 22  | Implement wallet internal transfer | A chuyển B qua ledger                     |
| 23  | Dựng `fintech-payment-service`     | Payment entity + status                   |
| 24  | Payment state machine              | INITIATED → PROCESSING → SUCCEEDED/FAILED |
| 25  | Implement mock payment rails       | internal, mock_bank, mock_card            |
| 26  | Tích hợp payment → ledger          | Payment success thì post ledger           |
| 27  | Implement refund                   | Refund tạo reverse ledger transaction     |
| 28  | Implement retry/circuit breaker    | Resilience4j cho mock provider            |

Kết quả tuần 4:

```txt
Có internal transfer
Có payment route
Có refund
Có retry/circuit breaker
Có ledger posting cho payment
```

---

## Tuần 5 — Risk + Loan

| Day | Việc cần làm                       | Output                       |
| --- | ---------------------------------- | ---------------------------- |
| 29  | Dựng `fintech-risk-service`        | Rule, RiskDecision           |
| 30  | Implement payment risk rules       | amount limit, velocity check |
| 31  | Payment gọi risk trước khi execute | APPROVE/REVIEW/REJECT        |
| 32  | Dựng `fintech-loan-service`        | Loan entity + status         |
| 33  | Implement loan application         | Borrower apply loan          |
| 34  | Implement credit scoring rule      | income, amount, history mock |
| 35  | Implement loan approval            | APPROVED/REJECTED            |

Kết quả tuần 5:

```txt
Payment có risk check
Loan có apply/score/approve
Risk service có rule engine cơ bản
```

---

## Tuần 6 — Loan Disbursement, Repayment, Settlement, Reconciliation

| Day | Việc cần làm                          | Output                     |
| --- | ------------------------------------- | -------------------------- |
| 36  | Implement loan funding                | Investor funding mock      |
| 37  | Implement loan disbursement           | Loan → payment → ledger    |
| 38  | Generate repayment schedule           | Installments               |
| 39  | Implement repayment                   | Borrower repay installment |
| 40  | Overdue detection job                 | Mark overdue installment   |
| 41  | Dựng `fintech-settlement-service`     | Settlement batch           |
| 42  | Dựng `fintech-reconciliation-service` | Import CSV + matching      |

Kết quả tuần 6:

```txt
Loan chạy end-to-end
Có repayment schedule
Có settlement batch
Có reconciliation import/matching
```

---

## Tuần 7 — Notification, Audit, Report, Observability

| Day | Việc cần làm                        | Output                          |
| --- | ----------------------------------- | ------------------------------- |
| 43  | Dựng `fintech-notification-service` | Consume events, mock email      |
| 44  | Dựng `fintech-audit-service`        | Consume all critical events     |
| 45  | Dựng `fintech-report-service`       | Payment/loan/settlement reports |
| 46  | Thêm correlation ID toàn hệ thống   | Request trace ID                |
| 47  | Thêm Actuator + metrics             | `/actuator/health`, metrics     |
| 48  | Thêm OpenTelemetry + Jaeger         | Trace payment flow              |
| 49  | Viết runbook debug                  | `incident-runbook.md`           |

Kết quả tuần 7:

```txt
Có audit trail
Có notification
Có report
Có metrics/tracing/logging
```

---

## Tuần 8 — Hardening, tests, demo, portfolio

| Day | Việc cần làm                    | Output                               |
| --- | ------------------------------- | ------------------------------------ |
| 50  | Viết integration test ledger    | Test double-entry, idempotency       |
| 51  | Viết integration test payment   | Test success/fail/refund             |
| 52  | Viết integration test loan      | Test apply/approve/disburse/repay    |
| 53  | Viết reconciliation test        | Missing, duplicated, amount mismatch |
| 54  | Viết Docker Compose full system | One command run                      |
| 55  | Viết API collection             | Postman/Bruno collection             |
| 56  | Viết demo script                | Demo 15 phút                         |
| 57  | Viết architecture README        | System overview + diagrams           |
| 58  | Viết case study bằng tiếng Anh  | “Building a FinTech Core Platform”   |
| 59  | Refactor code, clean docs       | Polish                               |
| 60  | Quay demo / chuẩn bị CV bullet  | Final portfolio                      |

Kết quả tuần 8:

```txt
Project chạy được
Có test
Có docs
Có demo
Có case study
Có CV bullet
```

---

# 8. Luồng demo ấn tượng nhất cho nhà tuyển dụng

Bạn nên chuẩn bị demo theo kịch bản này:

```txt
1. Register customer
2. Submit KYC
3. Admin approves KYC
4. System creates wallet
5. Customer top-up mock money
6. Customer transfers money to another wallet
7. Ledger records balanced double-entry transaction
8. Customer makes payment
9. Risk service evaluates payment
10. Payment succeeds
11. Refund payment
12. Loan application submitted
13. Risk service scores loan
14. Admin approves loan
15. Loan disbursed
16. Repayment schedule generated
17. Borrower repays installment
18. Settlement batch generated
19. Bank statement CSV imported
20. Reconciliation detects mismatch
21. Audit service shows full trace
22. Jaeger shows distributed trace
```

Đây là demo cực mạnh vì nó cho thấy bạn hiểu **nghiệp vụ + distributed system + financial correctness**.

---

# 9. Task breakdown mẫu cho GitHub Issues

Mỗi task nên theo format:

```md
## Context

Why this task exists.

## Business Rule

What domain rule this task must satisfy.

## Technical Scope

What needs to be implemented.

## Acceptance Criteria

- [ ] API works
- [ ] DB migration exists
- [ ] Unit test exists
- [ ] Integration test exists
- [ ] Event published/consumed if needed
- [ ] Documentation updated
```

Ví dụ issue:

```md
# Implement double-entry ledger posting

## Context

Every financial transaction must be recorded as balanced debit and credit postings.

## Business Rule

A journal entry is valid only when total debit equals total credit.

## Technical Scope

- Create ledger_accounts table
- Create journal_entries table
- Create postings table
- Implement PostTransactionUseCase
- Implement idempotency check
- Publish LedgerTransactionPosted event

## Acceptance Criteria

- [ ] Balanced transaction is accepted
- [ ] Unbalanced transaction is rejected
- [ ] Duplicate idempotency key returns original result
- [ ] Balance can be calculated from postings
- [ ] Integration test passes
```

---

# 10. Các case điển hình cần cover theo module

## Auth Service

```txt
register
login
refresh token
logout
role-based access
admin-only endpoint
```

## KYC Service

```txt
submit KYC
approve KYC
reject KYC
resubmit after rejection
KYC approved event
```

## Wallet Service

```txt
create wallet after KYC approval
freeze wallet
close wallet
internal transfer
insufficient balance
```

## Ledger Service

```txt
create account
post balanced transaction
reject unbalanced transaction
idempotent posting
reverse transaction
get balance
get statement
```

## Payment Service

```txt
initiate payment
risk rejected payment
provider timeout
provider success
provider failure
refund successful payment
duplicate idempotency key
```

## Risk Service

```txt
amount too large
too many transactions in short time
new device mock
blacklisted user
credit score for loan
```

## Loan Service

```txt
apply loan
approve loan
reject loan
fund loan
disburse loan
generate schedule
repay installment
overdue installment
close loan
```

## Settlement Service

```txt
create settlement batch
calculate platform fee
calculate merchant receivable
mark settled
```

## Reconciliation Service

```txt
external record matched
internal record missing
external record missing
amount mismatch
duplicated transaction
manual resolution
```

---

# 11. Database/event design mức portfolio

## Ledger tables

```txt
ledger_accounts
journal_entries
postings
idempotency_keys
outbox_events
```

## Payment tables

```txt
payments
payment_attempts
payment_refunds
payment_events
idempotency_keys
outbox_events
```

## Loan tables

```txt
loans
loan_applications
repayment_schedules
installments
loan_events
outbox_events
```

## Reconciliation tables

```txt
statement_files
statement_records
reconciliation_jobs
reconciliation_matches
reconciliation_mismatches
```

## Event catalog

```txt
user.registered.v1
kyc.approved.v1
wallet.created.v1
ledger.transaction_posted.v1
payment.initiated.v1
payment.succeeded.v1
payment.failed.v1
payment.refunded.v1
loan.submitted.v1
loan.approved.v1
loan.disbursed.v1
repayment.received.v1
settlement.batch_created.v1
reconciliation.mismatch_detected.v1
```

---

# 12. Điều nên ghi trong CV sau khi hoàn thành

Bạn có thể viết như này:

```txt
Built a Java/Spring Boot microservice-based FinTech Core Platform simulating wallet, ledger, payment, lending, settlement, and reconciliation workflows. Designed a double-entry ledger engine with idempotency, audit trail, transactional outbox, Kafka-based event propagation, and reconciliation mismatch detection. Implemented payment routing, risk evaluation, loan lifecycle state machine, repayment schedule, distributed tracing, metrics, and Docker Compose local environment.
```

Bản tiếng Việt:

```txt
Xây dựng hệ thống FinTech Core Platform theo kiến trúc microservice bằng Java/Spring Boot, mô phỏng các nghiệp vụ ví điện tử, ledger kế toán kép, thanh toán, cho vay, settlement và reconciliation. Thiết kế ledger engine theo double-entry accounting, hỗ trợ idempotency, audit trail, transactional outbox, Kafka event, phát hiện sai lệch đối soát, payment routing, risk evaluation, loan lifecycle state machine, repayment schedule và distributed tracing.
```

---

# 13. Ưu tiên nếu bị thiếu thời gian

Nếu 60 ngày không kịp, cắt theo thứ tự này:

## Phải giữ

```txt
auth-service
user-service
kyc-service
wallet-service
ledger-service
payment-service
risk-service
loan-service
```

## Có thể làm đơn giản

```txt
notification-service
audit-service
report-service
```

## Có thể mock

```txt
settlement-service
reconciliation-service
```

Nhưng **không được cắt ledger-service**, vì đây là phần chứng minh bạn hiểu domain tài chính thật sự.

---

# 14. Kết luận hướng làm

Roadmap tốt nhất cho bạn là:

```txt
Tuần 1: Docs + architecture + local infra
Tuần 2: Auth + user + KYC
Tuần 3: Wallet + ledger
Tuần 4: Payment switch
Tuần 5: Risk + loan
Tuần 6: Repayment + settlement + reconciliation
Tuần 7: Notification + audit + report + observability
Tuần 8: Test + demo + portfolio polish
```

Trong project này, **ledger-service là trái tim**, **payment-service là hệ tuần hoàn**, **risk-service là bộ lọc an toàn**, **loan-service là nghiệp vụ banking**, còn **settlement/reconciliation/audit** là phần khiến project của bạn trông giống hệ thống tài chính thực tế thay vì app CRUD thông thường.

[1]: https://www.moderntreasury.com/journal/accounting-for-developers-part-ii?utm_source=chatgpt.com "Accounting For Developers, Part II: Ledgering for a Wallet ..."
[2]: https://spring.io/projects/spring-cloud-gateway?utm_source=chatgpt.com "Spring Cloud Gateway"
[3]: https://docs.github.com/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects?utm_source=chatgpt.com "About Projects - GitHub Docs"
[4]: https://www.fatf-gafi.org/content/dam/fatf-gafi/guidance/Guidance-on-Digital-Identity.pdf?utm_source=chatgpt.com "Guidance on Digital Identity"
[5]: https://stripe.dev/blog/ledger-stripe-system-for-tracking-and-validating-money-movement?utm_source=chatgpt.com "Ledger: Stripe's system for tracking and validating money ..."
