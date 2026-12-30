# 01: Authentication and Organizations

## Purpose

Establish who the User is, which Organizations they can access, and what they may do there. Every later module depends on this foundation.

## Scope

**In scope:** accounts, Organizations, membership, direct permissions, tenant isolation, owner protection, and permission auditing.

**Out of scope:** password-based login, Ownership Transfer, roles, permission bundles, Storage-level permissions, branches, and Storage management. Storages are built in [02](../02-PRODUCTS-AND-INVENTORY/README.md).

## Features

- User registration and login, using an email Magic Link or email OTP
- Organization creation, requiring only a name
- Organization name editing by Owners
- Organization membership by email invitation, valid for 7 days
- Multiple Organizations per User
- Direct Permission Assignment
- Organization-level tenant isolation
- Owner protection
- Permission change audit log

## Dependencies

None. This is the first sub-project.

## Business Rules

ORG-1 to ORG-16, AUT-1, AUT-2, and ACC-1 to ACC-6 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Access is enforced on the server at the data-access layer.
- A permission in one Organization grants nothing in another.
- A User can work in multiple Organizations simultaneously. Do not restrict them to one active Organization at a time.
- "Owner" is a protected relationship, not a role.
- Permissions are scoped to the Organization only.
- The audit log records only the approved fields.

See [Authentication and Authorization](../../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md) and [Multi-Tenant Architecture](../../DEVELOPMENT/MULTI_TENANT_ARCHITECTURE.md).

## Related ADRs

- [ADR-001: Technology stack](../../DECISIONS/ADR-001-TECHNOLOGY-STACK.md)
- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register):

- **Before design is complete:** PD-07, PD-14, PD-15, PD-28, PD-30
- **Before implementation:** PD-06, PD-08, PD-09

Also needed before design is complete: the points that PD-01, PD-03, and PD-05 [do not cover](../../DECISIONS/README.md#resolved).

## Implementation Status

**Not started.** No design has been written or approved.
