# Week 04 - Payment

## Goal

Implement payment initiation, risk check, provider simulation, ledger posting, and refund.

## Tasks

* Create payment model and state machine.
* Add idempotent payment initiation.
* Integrate risk-service decision.
* Simulate payment provider success, failure, and timeout.
* Post successful payment to ledger.
* Implement refund flow.
* Publish payment events.

## Definition of Done

* Payment can succeed, fail, retry, and refund.
* Payment success and refund are reflected in ledger.
* Payment events feed settlement and reporting.
