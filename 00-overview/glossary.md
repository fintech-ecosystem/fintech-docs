# Glossary

## Ledger

A system that records financial transactions as debit and credit postings.

## Double-Entry Accounting

An accounting method where every transaction has at least one debit and one credit, and total debit must equal total credit.

## Journal Entry

A financial transaction record containing multiple postings.

## Posting

A single debit or credit line inside a journal entry.

## Wallet

A customer-facing account container. It does not directly store source-of-truth balance.

## Payment

A request to move money from one party to another.

## Settlement

The process of calculating final payable or receivable amounts after payment completion.

## Reconciliation

The process of comparing internal financial records with external records, such as bank statements.

## KYC

Know Your Customer. The process of verifying customer identity.

## AML

Anti-Money Laundering. Controls used to detect suspicious financial activity.

## Risk Decision

A decision produced by the risk service: `APPROVE`, `REVIEW`, or `REJECT`.

## Idempotency Key

A client-generated key used to ensure the same request is processed once even if retried.

## Transactional Outbox

A pattern where a service stores domain events in the same database transaction as business state changes, then publishes them asynchronously.

## Loan

A credit product that allows a borrower to receive funds and repay over time.
