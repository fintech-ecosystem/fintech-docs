# Database Per Service

## Decision

Each service owns a separate PostgreSQL database or schema in local development. In production-like design, services are treated as independent database owners.

## Why

* Prevent accidental cross-domain coupling.
* Make ownership explicit.
* Allow independent migration.
* Match microservice deployment boundaries.

## Rules

* No service can directly query another service database.
* Data sharing happens through APIs, events, or read models.
* Database migrations are owned by the service repository.
* IDs shared across services must be stable public identifiers, not internal primary keys.

## Local Development Databases

| Service | Database |
|---|---|
| auth-service | auth_db |
| user-service | user_db |
| kyc-service | kyc_db |
| wallet-service | wallet_db |
| ledger-service | ledger_db |
| payment-service | payment_db |
| risk-service | risk_db |
| loan-service | loan_db |
| settlement-service | settlement_db |
| reconciliation-service | reconciliation_db |
| notification-service | notification_db |
| audit-service | audit_db |
| report-service | report_db |
