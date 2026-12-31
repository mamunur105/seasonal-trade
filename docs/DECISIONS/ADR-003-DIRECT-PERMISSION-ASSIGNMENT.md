# ADR-003: Direct Permission Assignment

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

Several Users can work in one Organization with different responsibilities, and one User can belong to several Organizations. Access must be controlled per person and per business.

## Problem Statement

How are Users authorized to act within an Organization?

## Decision

1. Permissions are assigned **directly to individual Users**.
2. Role-Based Access Control is not used. There are no predefined roles and no role-based permission bundles.
3. Every assignment has an appropriate scope. A permission held in one Organization grants nothing in another.
4. Owners retain full access to their Organizations, and ownership is protected.
5. Permission changes are auditable.
6. Users cannot escalate their own permissions or grant access without authorization.

"Owner" describes a User's protected relationship to an Organization. It is not a role and must not become the start of a role system.

This decision does not define the permission catalog, its structure, or its Storage-level scope (**PD-03**), or the ownership and transfer rules (**PD-04**). Both are designed in sub-project 01. See the [pending decisions register](README.md#pending-decisions-register).

## Alternatives Considered

The approved requirements stated this model directly. These alternatives are recorded for context:

| Alternative | Trade-off |
|---|---|
| Role-Based Access Control | Faster to assign to many Users, but explicitly excluded |
| Direct permissions plus role templates | Convenient, but reintroduces role-based bundles, which are excluded |

## Consequences

**Positive**

- Access can match each person's actual responsibilities.
- A User's access is visible directly, without resolving roles.

**Negative**

- Granting many permissions one at a time takes more effort. Any convenience feature must not become a role or bundle.
- Permission checks run on every protected operation, so they need consistent placement and efficient lookup.

## Related Decisions

- [ADR-001: Technology stack](ADR-001-TECHNOLOGY-STACK.md)
- [ADR-002: Multi-tenant architecture](ADR-002-MULTI-TENANT-ARCHITECTURE.md)
- Membership by invitation: [PD-05](README.md#resolved), Accepted
- Ownership Transfer: not part of the approved scope (ORG-8 in [Business Requirements](../DEVELOPMENT/BUSINESS_REQUIREMENTS.md#organizations))
- Permission scope: [PD-03](README.md#resolved), Accepted. Organization level only, with no Storage-level permissions
- Ownership: [PD-04](README.md#resolved), Accepted
- Permission management by the Owner only, and the membership lifecycle: [D2 and D3](README.md#follow-up-approvals), Approved
- Pending: PD-33 (permission list, definitions, and naming convention)
