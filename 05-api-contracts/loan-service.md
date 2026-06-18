# Loan Service Contract Notes

## Purpose

Loan service owns loan applications, approval state, disbursement, repayment schedule, repayment recording, overdue detection, and closure.

## Main APIs

| Method | Path | Purpose |
|---|---|---|
| POST | `/loans/applications` | Submit loan application |
| GET | `/loans/{loanId}` | Get loan detail |
| POST | `/loans/{loanId}/approve` | Approve loan |
| POST | `/loans/{loanId}/reject` | Reject loan |
| POST | `/loans/{loanId}/disburse` | Disburse loan |
| POST | `/loans/{loanId}/repayments` | Record repayment |
| GET | `/loans/{loanId}/schedule` | Get repayment schedule |

## Main Events

* loan.application_submitted.v1
* loan.approved.v1
* loan.rejected.v1
* loan.disbursed.v1
* loan.repayment_received.v1
* loan.overdue_detected.v1
* loan.closed.v1

## Notes

* Approval should use risk-service decision.
* Disbursement and repayment must create ledger postings.
* Scheduled jobs can detect overdue installments.
