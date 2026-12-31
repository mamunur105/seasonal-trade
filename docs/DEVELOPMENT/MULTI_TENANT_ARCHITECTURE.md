# Multi-Tenant Architecture

Approved in [ADR-002](../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md) and [PD-02](../DECISIONS/README.md#resolved).

## Model

```mermaid
flowchart TD
    U[User] -->|member of| O1[Organization A]
    U -->|member of| O2[Organization B]
    O1 --> S1[Storage: warehouse]
    O1 --> S2[Storage: shop]
    O2 --> S3[Storage: warehouse]
```

- The Organization is the tenant.
- A Storage is a location inside an Organization, not a tenant.
- User accounts exist outside any single Organization. Access comes from membership and permissions. A User joins an existing Organization only by [email invitation](AUTHENTICATION_AUTHORIZATION.md#organization-invitations).
- There is no Branch entity.

## Database Layout

- All Organizations share one PostgreSQL database. Do not create separate databases per Organization.
- Every Organization-owned business record contains `organization_id`.
- `organization_id` is the stable Organization identifier. Renaming an Organization never changes it (ORG-13, ORG-14).

## Mandatory Isolation Rules

1. Establish the signed-in User on the server for every request.
2. Treat an Organization ID from a URL, form, cookie, or request body as untrusted until the User's membership is verified. Check permissions on the server before granting data access, in the [approved order](AUTHENTICATION_AUTHORIZATION.md#check-order).
3. Limit every Organization-scoped read and write to the verified Organization, including lookups by ID.
4. When an operation references other records, such as a Product or Storage, verify that they belong to the same Organization.
5. Enforce these rules in the data-access layer, not separately in each page.
6. Apply the same rules to exports, reports, background work, and cached data. Any cache key for tenant data includes the Organization.
7. Do not reveal whether a record exists in another Organization.
8. Fail closed: with no verified Organization context, return no data.

## Working in Multiple Organizations

A User can work in multiple Organizations simultaneously (ORG-6). The system must not restrict a User to one active Organization at a time.

Isolation still applies in full:

- Each Organization-scoped operation identifies the one Organization it applies to, and access is verified for that Organization.
- Permissions are evaluated separately for each Organization and do not carry over (ORG-7).
- Data from different Organizations is never mixed (ORG-4).
- Every report covers exactly one Organization. Combined Organization reporting is prohibited, with no exceptions (RPT-7).

Rule IDs refer to [Business Requirements](BUSINESS_REQUIREMENTS.md). Users switch Organizations from the Organization switcher (NAV-3). How each page identifies its Organization is part of the sub-project 01 design.

## Verification

Every module includes tests that attempt cross-Organization access. See [Testing Strategy](TESTING_STRATEGY.md#tenant-isolation-tests).

## Open Decisions

- PD-28: retention and Organization closure

See the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).
