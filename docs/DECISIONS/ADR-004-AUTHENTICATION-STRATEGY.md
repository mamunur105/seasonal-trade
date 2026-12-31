# ADR-004: Authentication Strategy

- **Status:** Accepted
- **Date:** 2026-12-31

## Context

Passwordless email sign-in was approved in [PD-01](README.md#resolved), which left the library and the session strategy open. The approved stack is Next.js, Prisma, and PostgreSQL ([ADR-001](ADR-001-TECHNOLOGY-STACK.md)).

## Problem Statement

Which library handles authentication, and how are sessions kept?

## Decision

The user approved:

1. **Better Auth** is the authentication library.
2. Sessions are **database sessions**.
3. Users sign in with a **Magic Link** or an **Email OTP**.
4. Password-based authentication is not supported.

## Alternatives Considered

| Alternative | Trade-off |
|---|---|
| Auth.js | Widely used, but now maintained by the Better Auth team |
| Hosted authentication service | Least to operate, but adds a recurring cost and places user data with a third party |

Both were presented to the user before the selection. The user did not record specific reasons for declining them.

## Consequences

**Positive**

- A session can be ended on the server by removing its record.
- User and session data stay in the project's own database.

**Negative**

- Better Auth adds its own tables and conventions, which the sub-project 01 database design must include.
- Sign-in depends entirely on email delivery.

## Related Decisions

- [ADR-001: Technology stack](ADR-001-TECHNOLOGY-STACK.md)
- [ADR-003: Direct Permission Assignment](ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- Sign-in methods: [PD-01](README.md#resolved), Accepted
- Email provider: [PD-14](README.md#resolved), Accepted
