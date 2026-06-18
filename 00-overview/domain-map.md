# Domain Map - FinTech Core Platform

## 1. Purpose

This document describes the main business domains of the FinTech Core Platform and how they relate to each other.

The goal is to avoid building services blindly. Each service must exist because it owns a clear business capability.

## 2. High-Level Domain Map

```txt
Customer Onboarding
        |
        v
User + KYC
        |
        v
Wallet
        |
        v
Ledger  <-----------------------------+
        |                               |
        v                               |
Payment Processing                     |
        |                               |
        +-------> Risk Evaluation       |
        |                               |
        v                               |
Settlement                             |
        |                               |
        v                               |
Reconciliation ------------------------+

Loan
 |
 +-------> Risk Evaluation
 |
 +-------> Payment / Ledger
 |
 +-------> Repayment / Overdue
```

## 3. Core Domains

### 3.1. Ledger Domain

The ledger domain is the financial source of truth.

Responsibilities:

* Create ledger accounts.
* Record journal entries.
* Record debit and credit postings.
* Validate that every transaction is balanced.
* Calculate balances from postings.
* Support reversal.
* Provide account statements.
* Publish ledger transaction events.

Main service:

* `fintech-ledger-service`

### 3.2. Payment Domain

The payment domain handles payment initiation, routing, execution, retry, and refund.

Responsibilities:

* Create payment requests.
* Validate idempotency keys.
* Evaluate risk.
* Route payments to selected rails.
* Handle provider success, failure, and timeout.
* Trigger ledger posting.
* Support refund and reversal.
* Publish payment events.

Main service:

* `fintech-payment-service`

### 3.3. Wallet Domain

The wallet domain manages customer wallets. Wallet service does not own the source-of-truth balance. Balance is derived from ledger postings.

Responsibilities:

* Create wallet.
* Freeze wallet.
* Close wallet.
* Request internal transfer.
* Query wallet summary.

Main service:

* `fintech-wallet-service`

### 3.4. Loan Domain

The loan domain handles borrowing, approval, funding, disbursement, repayment, and overdue detection.

Responsibilities:

* Submit loan application.
* Evaluate credit risk.
* Approve or reject loan.
* Fund loan.
* Disburse loan.
* Generate repayment schedule.
* Record repayment.
* Detect overdue installments.
* Close loan.

Main service:

* `fintech-loan-service`

## 4. Supporting Domains

| Domain | Responsibility | Service |
|---|---|---|
| Identity and Access | Register users, login, issue tokens, manage roles | `fintech-auth-service`, `fintech-user-service` |
| KYC | Submit, review, approve, or reject identity verification | `fintech-kyc-service` |
| Risk | Evaluate payment and loan risk | `fintech-risk-service` |
| Settlement | Group successful payments into settlement batches | `fintech-settlement-service` |
| Reconciliation | Compare internal records with external statements | `fintech-reconciliation-service` |
| Notification | Send mock email, SMS, and webhook notifications | `fintech-notification-service` |
| Audit | Record sensitive actions and financial state transitions | `fintech-audit-service` |
| Reporting | Provide operational reports | `fintech-report-service` |

## 5. Most Important Rule

The platform must never treat wallet balance as a simple mutable column.

Correct model:

```txt
Balance = sum(credits) - sum(debits)
```

The ledger is the source of truth.
