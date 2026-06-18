# API Gateway Contract Notes

## Purpose

API Gateway is the public entrypoint for client traffic and cross-cutting API concerns.

## Responsibilities

* Route requests to backend services.
* Validate access tokens for protected routes.
* Apply CORS policy.
* Propagate correlation IDs.
* Expose aggregated OpenAPI links.

## Route Groups

| Path Prefix | Target Service | Auth |
|---|---|---|
| `/api/auth/**` | auth-service | Public/Protected |
| `/api/users/**` | user-service | Protected |
| `/api/kyc/**` | kyc-service | Protected |
| `/api/wallets/**` | wallet-service | Protected |
| `/api/payments/**` | payment-service | Protected |
| `/api/loans/**` | loan-service | Protected |
| `/api/reports/**` | report-service | Admin/Ops |

## Required Headers

* `Authorization`
* `X-Correlation-Id`
* `Idempotency-Key` for financial write APIs
