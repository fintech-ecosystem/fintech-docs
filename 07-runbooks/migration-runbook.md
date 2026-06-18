# Migration Runbook

## Purpose

This document describes how database migrations should be created, reviewed, and applied.

## Rules

* Each service owns its own migrations.
* Migrations must be backward compatible when possible.
* Financial tables must avoid destructive changes.
* Seed data must be separate from schema migrations.

## Local Migration Steps

```txt
Start database
-> Run service migration command
-> Verify schema
-> Run integration tests
```

## Review Checklist

* Does the migration affect financial records?
* Does it preserve auditability?
* Does it require data backfill?
* Does it need rollback instructions?
