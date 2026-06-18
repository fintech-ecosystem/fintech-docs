# Customer Onboarding Flow

## Goal

Customer can register, complete KYC, and receive a default wallet.

## Flow

```txt
Register
-> Login
-> Create customer profile
-> Submit KYC
-> Admin review
-> Approve KYC
-> Create wallet
-> Create ledger account
```

## Services Involved

* auth-service
* user-service
* kyc-service
* wallet-service
* ledger-service
* notification-service
* audit-service

## Events

* user.registered.v1
* kyc.submitted.v1
* kyc.approved.v1
* wallet.created.v1
* ledger.account_created.v1

## Business Rules

* A customer must have a unique email or phone number.
* A wallet can only be activated after KYC approval.
* KYC rejection must not create a wallet.
* All review actions must be audited.
