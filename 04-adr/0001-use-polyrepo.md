# ADR 0001 - Use Polyrepo Architecture

## Status

Accepted

## Context

The platform contains multiple independent microservices. Each service should be independently developed, tested, versioned, and deployed.

## Decision

Use polyrepo architecture. Each service will have its own Git repository.

## Consequences

### Positive

* Clear service ownership.
* Independent build and deployment.
* Better simulation of a real microservice organization.
* Easier to demonstrate service boundaries.

### Negative

* More repository management overhead.
* Shared contract and common library versioning must be handled carefully.
* Local development requires orchestration through fintech-local-dev.
