# Security Architecture

## Purpose

This document defines the security model for authentication, authorization, service-to-service calls, and sensitive financial operations.

## Authentication

* Customers and admins authenticate through auth-service.
* API Gateway validates access tokens for protected APIs.
* Refresh tokens are managed by auth-service.

## Authorization

Initial roles:

* `CUSTOMER`
* `ADMIN`
* `RISK_OFFICER`
* `OPS_OFFICER`
* `SYSTEM`

## API Security Rules

* Public endpoints are limited to registration, login, refresh token, and health checks.
* Financial operations require authenticated users.
* Admin and ops actions require role checks.
* Service-to-service APIs require internal credentials or trusted network policy in local simulation.

## Sensitive Operations

The following operations must create audit logs:

* KYC approval or rejection
* Wallet freeze or close
* Ledger posting or reversal
* Payment refund
* Loan approval or rejection
* Manual reconciliation resolution

## Data Protection

* Passwords must be hashed.
* Sensitive identifiers should not be logged.
* Logs must include correlation IDs but avoid secrets and tokens.
