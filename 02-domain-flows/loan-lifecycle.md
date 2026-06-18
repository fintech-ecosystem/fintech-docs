# Loan Lifecycle

## Goal

Customer can apply for a loan, receive a risk decision, get funds disbursed, repay installments, and close the loan.

## Flow

```txt
Submit application
-> Evaluate risk and credit score
-> Approve or reject
-> Generate loan contract
-> Disburse principal
-> Generate repayment schedule
-> Collect repayments
-> Detect overdue installments
-> Close loan
```

## Loan States

```txt
SUBMITTED
-> UNDER_REVIEW
-> APPROVED
-> DISBURSED
-> ACTIVE
-> OVERDUE
-> CLOSED
```

## Services Involved

* loan-service
* risk-service
* payment-service
* ledger-service
* notification-service
* audit-service

## Business Rules

* Loan amount must be within product limits.
* Risk service returns `APPROVE`, `REVIEW`, or `REJECT`.
* Disbursement must create ledger postings.
* Repayment must reduce outstanding principal and interest.
* Overdue detection runs on scheduled jobs.
