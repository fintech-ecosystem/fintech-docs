# Local Runbook

## Purpose

This document explains how to run the FinTech Core Platform locally.

## Prerequisites

* Java 21
* Maven or Gradle
* Docker
* Docker Compose
* PostgreSQL client
* Kafka UI optional
* Postman or Bruno

## Steps

### 1. Clone Repositories

```bash
git clone git@github.com:your-org/fintech-local-dev.git
git clone git@github.com:your-org/fintech-common-java.git
git clone git@github.com:your-org/fintech-contracts.git
git clone git@github.com:your-org/fintech-auth-service.git
git clone git@github.com:your-org/fintech-user-service.git
git clone git@github.com:your-org/fintech-kyc-service.git
git clone git@github.com:your-org/fintech-wallet-service.git
git clone git@github.com:your-org/fintech-ledger-service.git
git clone git@github.com:your-org/fintech-payment-service.git
```

### 2. Start Dependencies

```bash
cd fintech-local-dev
docker compose up -d
```

### 3. Run Services

TBD after service repositories are created.

### 4. Verify Health

Check each service:

```bash
curl http://localhost:8080/actuator/health
```
