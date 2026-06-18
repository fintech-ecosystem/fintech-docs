# Incident Runbook

## Purpose

This document describes how to handle operational incidents in the simulated platform.

## Incident Types

* Payment stuck in processing.
* Ledger posting failed.
* Outbox event not published.
* Duplicate event consumed.
* Reconciliation mismatch spike.
* Service unavailable.

## Triage Steps

1. Identify affected flow and correlation ID.
2. Check API Gateway logs.
3. Check producer service logs.
4. Check database state.
5. Check outbox table.
6. Check Kafka topic and consumer lag.
7. Check downstream service logs.
8. Record incident notes.

## Financial Safety Rules

* Do not manually mutate wallet balance.
* Prefer compensating ledger entries over direct updates.
* Preserve original records.
* Audit every manual resolution.
