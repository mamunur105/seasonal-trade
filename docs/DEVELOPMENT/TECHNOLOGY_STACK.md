# Technology Stack

## Confirmed

Approved in [ADR-001](../DECISIONS/ADR-001-TECHNOLOGY-STACK.md).

| Layer | Technology |
|---|---|
| Frontend | Next.js / React |
| Language | TypeScript |
| Backend | Next.js server-side capabilities |
| Database | PostgreSQL |
| ORM | Prisma |

### Versions and Package Manager

Approved in [PD-06](../DECISIONS/README.md#resolved).

| Item | Decision |
|---|---|
| Next.js, TypeScript, PostgreSQL, Prisma | Latest stable. Exact version numbers are set at project setup |
| Node.js | Latest LTS. The exact version number is set at project setup |
| Package manager | pnpm |

### Authentication

Approved in [ADR-004](../DECISIONS/ADR-004-AUTHENTICATION-STRATEGY.md). **Better Auth** provides Magic Link and Email OTP sign-in, with **database sessions**. Password-based authentication is not supported.

### Email

Approved in [PD-14](../DECISIONS/README.md#resolved). **Resend** sends Magic Link, OTP, and Organization invitation emails. An SMS provider is out of scope.

## Proposed

Not approved. Do not install or depend on these yet.

| Area | Proposal | Decision |
|---|---|---|
| Styling | Tailwind CSS | PD-09 |

## Open

No option has been selected. Details are in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).

| Area | Decision |
|---|---|
| Test tools and continuous integration | PD-08 |
| UI, validation, and chart libraries | PD-09 |
| Hosting and deployment | PD-10 |
| Caching, including Redis | PD-11 |
| Queues or background jobs | PD-12 |
| File or object storage | PD-13 |

## Rules

1. Do not add a technology, service, or significant dependency without user approval.
2. Record an approved addition in an ADR when it is significant, then update this page.
3. Check the official documentation for the version in use before relying on an API. Next.js and Prisma APIs change between major versions.
4. Record the exact version numbers here at project setup.
