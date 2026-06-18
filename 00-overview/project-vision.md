# Project Vision - FinTech Core Platform

## 1. Vision

The FinTech Core Platform is a learning-focused financial system that simulates the core workflows of a modern fintech or digital banking platform.

The system helps developers understand how financial platforms handle money movement, ledger accounting, payments, lending, risk, settlement, reconciliation, auditability, and reporting.

The final result should be a portfolio-level project that demonstrates both technical backend engineering skills and practical fintech domain understanding.

## 2. Why This Project Exists

Many backend projects only demonstrate CRUD operations. Real financial systems must also answer:

* Where did the money come from?
* Where did the money go?
* Why was a user charged?
* Why did a payment fail?
* Was the same request processed twice?
* Is the ledger balanced?
* Does the external statement match the internal system?
* Who approved a loan?
* When did the loan become overdue?
* Can every financial event be audited?

This project exists to answer those questions through a realistic microservice architecture.

## 3. Main Learning Goals

### 3.1. Domain Learning

* Digital wallet domain
* Ledger and accounting domain
* Payment processing domain
* Risk and fraud domain
* Loan and credit domain
* Settlement domain
* Reconciliation domain
* Audit and reporting domain

### 3.2. Technical Learning

* Java 21
* Spring Boot 3.x
* Spring Security
* Spring Cloud Gateway
* Spring Data JPA
* Spring Kafka
* PostgreSQL
* Redis
* Kafka
* Docker Compose
* Microservice architecture
* Database-per-service pattern
* Event-driven architecture
* Transactional outbox
* Idempotency
* Distributed tracing
* Metrics and monitoring
* Integration testing

## 4. Target Users

### Customer

A normal user who registers, completes KYC, owns a wallet, transfers money, makes payments, and applies for loans.

### Admin

A back-office user who reviews KYC profiles, approves loans, and checks operational reports.

### Risk Officer

A user who reviews risky payments, risky customers, and loan applications.

### Finance/Ops Officer

A user who checks settlement batches, imports bank statements, and resolves reconciliation mismatches.

### System Operator

A technical user who monitors logs, metrics, traces, and system health.

## 5. Main Business Capabilities

1. Customer registration and authentication.
2. Customer KYC submission and approval.
3. Wallet creation after KYC approval.
4. Internal wallet transfer.
5. Double-entry ledger posting.
6. Payment initiation and routing.
7. Risk evaluation before sensitive financial operations.
8. Loan application and credit scoring.
9. Loan approval, disbursement, repayment, and overdue detection.
10. Settlement batch generation.
11. Bank statement import and reconciliation.
12. Notification sending.
13. Audit logging.
14. Operational reporting.

## 6. Success Criteria

1. The system can run locally using Docker Compose.
2. A user can complete onboarding and receive a wallet.
3. Wallet transfer creates balanced ledger postings.
4. Payment flow supports success, failure, retry, and refund.
5. Loan flow supports application, approval, disbursement, repayment, and overdue.
6. Settlement batch can be generated from successful payments.
7. Reconciliation can detect missing, duplicated, and amount-mismatched transactions.
8. Every critical action is recorded in audit logs.
9. The system has API documentation and a demo script.
10. The developer can explain the business flow and technical design during interviews.

## 7. Non-Goals

* Process real money.
* Integrate with real banks.
* Store real card data.
* Connect to real KYC vendors.
* Implement full regulatory compliance.
* Replace a real core banking system.

## 8. Portfolio Positioning

This project should be presented as:

> A Java/Spring Boot microservice-based FinTech Core Platform that simulates wallet, ledger, payment, lending, settlement, and reconciliation workflows using double-entry accounting, Kafka event-driven communication, idempotency, transactional outbox, audit logging, and distributed tracing.
