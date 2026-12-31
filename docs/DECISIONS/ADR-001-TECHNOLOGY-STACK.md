# ADR-001: Technology Stack

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

The project is a new multi-tenant SaaS platform for seasonal product trading businesses. No application code exists. The system needs an interactive web interface, server-side business logic, and a relational store for linked financial and inventory records.

## Problem Statement

Which core technologies should the application be built on?

## Decision

The user selected:

| Layer | Technology |
|---|---|
| Frontend | Next.js / React |
| Language | TypeScript |
| Backend | Next.js server-side capabilities |
| Database | PostgreSQL |
| ORM | Prisma |

This decision covers only the technologies listed. It does not approve versions, authentication, hosting, caching, queues, file storage, styling, or external services. Those remain in the [pending decisions register](README.md#pending-decisions-register).

## Alternatives Considered

| Alternative | Trade-off |
|---|---|
| Laravel, PostgreSQL, and Inertia/React | Mature built-in authorization and queue support, but uses two languages |
| WordPress plugin | Familiar ecosystem, but a poor fit for strict tenant isolation and an inventory ledger |

Both were presented to the user before the selection. The user did not record specific reasons for declining them.

## Consequences

**Positive**

- One language across the interface and the server.
- PostgreSQL provides transactions, constraints, and exact numeric types, which the ledger and financial records need.
- Prisma provides typed data access and managed migrations.

**Negative**

- Authentication, authorization, and tenant isolation must be designed and assembled by the project.
- Next.js server code can be reached through several entry points, so each one must enforce authorization. See [Authentication and Authorization](../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md).
- Prisma's transaction and decimal APIs differ between releases, so the version must be fixed (PD-06) before data-access conventions are written.

## Related Decisions

- [ADR-002: Multi-tenant architecture](ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- Authentication methods: [PD-01](README.md#resolved), Accepted. Library and session strategy: [ADR-004](ADR-004-AUTHENTICATION-STRATEGY.md), Accepted
- Versions and package manager: [PD-06](README.md#resolved), Accepted
- API interface: [PD-07](README.md#resolved), Accepted
- Email provider: [PD-14](README.md#resolved), Accepted
- Pending: PD-08 to PD-13
