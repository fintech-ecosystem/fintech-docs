# Service Map

## Purpose

This document maps each microservice to its business responsibility, database ownership, APIs, events, and dependencies.

## Service Summary

| Service | Business Capability | Own DB | Main Communication |
|---|---|---|---|
| fintech-api-gateway | API routing and edge security | none | REST |
| fintech-auth-service | Authentication and token issuing | auth_db | REST |
| fintech-user-service | Customer profile | user_db | REST/Event |
| fintech-kyc-service | KYC workflow | kyc_db | REST/Event |
| fintech-wallet-service | Wallet management | wallet_db | REST/Event |
| fintech-ledger-service | Financial source of truth | ledger_db | REST/Event |
| fintech-payment-service | Payment processing | payment_db | REST/Event |
| fintech-risk-service | Risk decision | risk_db | REST |
| fintech-loan-service | Loan lifecycle | loan_db | REST/Event |
| fintech-settlement-service | Settlement batch | settlement_db | Event/REST |
| fintech-reconciliation-service | Statement matching | reconciliation_db | REST/Event |
| fintech-notification-service | Notifications | notification_db | Event |
| fintech-audit-service | Audit logs | audit_db | Event |
| fintech-report-service | Reports | report_db | REST |

## Dependency Notes

* Core financial services should not directly mutate another service database.
* Service-to-service calls must propagate correlation IDs.
* Commands should be idempotent where retries are possible.
* Financial state changes should publish events through an outbox.
