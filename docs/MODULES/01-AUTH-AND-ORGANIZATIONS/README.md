# 01: Authentication and Organizations

## Purpose

Establish who the User is, which Organizations they can access, and what they may do there. Every later module depends on this foundation.

## Scope

**In scope:** accounts, Organizations, membership, direct permissions, tenant isolation, owner protection, and permission auditing.

**Out of scope:** password-based login, Ownership Transfer, roles, permission bundles, Storage-level permissions, branches, and Storage management. Storages are built in [02](../02-PRODUCTS-AND-INVENTORY/README.md).

## Features

- User registration and login, using an email Magic Link or email OTP, with Better Auth and database sessions
- Organization creation, requiring only a name
- Organization name editing by Owners
- Organization membership by email invitation, valid for 7 days, with permissions selected by the Owner
- Invitation cancellation and member removal by the Owner
- Voluntary departure by members
- Multiple Organizations per User
- Direct Permission Assignment
- Organization-level tenant isolation
- Owner protection
- Audit log of permission changes and member departures

## Dependencies

None. This is the first sub-project.

## Business Rules

ORG-1 to ORG-24, AUT-1, AUT-2, ACC-1 to ACC-8, NAV-1 to NAV-5, and NAV-9 to NAV-12 in [Business Requirements](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md).

## Important Constraints

- Access is enforced on the server at the data-access layer.
- A permission in one Organization grants nothing in another.
- A User can work in multiple Organizations simultaneously. Do not restrict them to one active Organization at a time.
- "Owner" is a protected relationship, not a role.
- Permissions are scoped to the Organization only.
- Only the Owner manages permissions. Delegation is not allowed.
- The Owner cannot leave their own Organization.
- Permission change entries in the audit log record only the approved fields.
- Members uses the tabs Members, Invitations, and Audit Log. Organization overview and settings are one page. See [Navigation](../../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#navigation-and-page-structure).

See [Authentication and Authorization](../../DEVELOPMENT/AUTHENTICATION_AUTHORIZATION.md) and [Multi-Tenant Architecture](../../DEVELOPMENT/MULTI_TENANT_ARCHITECTURE.md).

## Related ADRs

- [ADR-001: Technology stack](../../DECISIONS/ADR-001-TECHNOLOGY-STACK.md)
- [ADR-002: Multi-tenant architecture](../../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- [ADR-003: Direct Permission Assignment](../../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md)
- [ADR-004: Authentication strategy](../../DECISIONS/ADR-004-AUTHENTICATION-STRATEGY.md)

## Open Questions

From the [pending decisions register](../../DECISIONS/README.md#pending-decisions-register):

- **Before design is complete:** PD-15, PD-28, PD-30, PD-33, PD-34
- **Before implementation:** PD-08, PD-09

## Implementation Status

**Not started.** No design has been written or approved.
