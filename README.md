# FinTech Core Platform Documentation

## 1. Overview

This repository contains the documentation for the FinTech Core Platform, a Java/Spring Boot microservice-based financial system simulation.

The purpose of this project is to learn and demonstrate real-world FinTech and banking domain knowledge through implementation of wallet, ledger, payment, lending, risk, settlement, reconciliation, notification, audit, and reporting services.

This project is designed for learning and portfolio demonstration. It is not intended for real-money production use.

## 2. Project Goals

The main goals of this project are:

1. Understand core FinTech and banking workflows.
2. Build a microservice system using Java and Spring Boot.
3. Implement money movement using double-entry ledger principles.
4. Learn financial correctness, idempotency, auditability, and reconciliation.
5. Practice event-driven architecture using Kafka.
6. Practice service boundaries and database-per-service design.
7. Build a project that can be presented to recruiters and interviewers.

## 3. Main Business Domains

The platform focuses on the following domains:

* Customer onboarding
* Authentication and authorization
* KYC verification
* Wallet management
* Double-entry ledger
* Internal transfer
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

## 4. Repository Structure

```txt
fintech-docs/
├── 00-overview/
├── 01-srs/
├── 02-domain-flows/
├── 03-architecture/
├── 04-adr/
├── 05-api-contracts/
├── 06-task-breakdown/
└── 07-runbooks/
```

## 5. Important Documents

### Overview

* `00-overview/project-vision.md`
* `00-overview/domain-map.md`
* `00-overview/service-map.md`
* `00-overview/glossary.md`

### Requirements

* `01-srs/srs-platform.md`

### Domain Flows

* `02-domain-flows/customer-onboarding-flow.md`
* `02-domain-flows/wallet-transfer-flow.md`
* `02-domain-flows/payment-flow.md`
* `02-domain-flows/loan-lifecycle.md`
* `02-domain-flows/settlement-flow.md`
* `02-domain-flows/reconciliation-flow.md`

### Architecture

* `03-architecture/system-context.md`
* `03-architecture/service-boundaries.md`
* `03-architecture/database-per-service.md`
* `03-architecture/event-driven-design.md`
* `03-architecture/security-architecture.md`

### ADR

* `04-adr/0001-use-polyrepo.md`
* `04-adr/0002-use-java-spring-boot.md`
* `04-adr/0003-use-database-per-service.md`
* `04-adr/0004-use-double-entry-ledger.md`
* `04-adr/0005-use-transactional-outbox.md`

### Task Breakdown

* `06-task-breakdown/roadmap-60-days.md`

### Runbooks

* `07-runbooks/local-runbook.md`
* `07-runbooks/migration-runbook.md`
* `07-runbooks/incident-runbook.md`
* `07-runbooks/demo-script.md`

## 6. System Repositories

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

## 7. Core Principle

The most important rule of this system is:

> Wallet balance is not updated directly. All financial balance must be derived from double-entry ledger postings.

This means:

* No direct balance mutation in wallet-service.
* Every money movement must create balanced debit and credit postings.
* Every financial operation must be traceable, auditable, and idempotent.

## 8. Recommended Reading Order

1. `00-overview/project-vision.md`
2. `00-overview/domain-map.md`
3. `00-overview/service-map.md`
4. `01-srs/srs-platform.md`
5. `02-domain-flows/payment-flow.md`
6. `02-domain-flows/loan-lifecycle.md`
7. `03-architecture/service-boundaries.md`
8. `06-task-breakdown/roadmap-60-days.md`
