# System Context

## Purpose

This document describes the FinTech Core Platform at the system boundary level.

## Context Diagram

```txt
Customer / Admin / Ops
        |
        v
API Gateway
        |
        v
FinTech Core Platform Services
        |
        +--> PostgreSQL per service
        +--> Redis
        +--> Kafka
        +--> Observability stack
        +--> Mock payment provider
        +--> Mock KYC provider
```

## External Actors

| Actor | Description |
|---|---|
| Customer | Uses wallet, payment, and loan features |
| Admin | Reviews KYC and operational tasks |
| Risk Officer | Reviews risky activity |
| Finance/Ops Officer | Handles settlement and reconciliation |
| System Operator | Monitors the system |

## External Systems

| System | Purpose |
|---|---|
| Mock KYC Provider | Simulates identity verification |
| Mock Payment Provider | Simulates external payment rail |
| Observability Stack | Metrics, logs, and traces |
