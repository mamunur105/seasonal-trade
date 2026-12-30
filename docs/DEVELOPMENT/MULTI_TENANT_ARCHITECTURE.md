# Multi-Tenant Architecture

Approved in [ADR-002](../DECISIONS/ADR-002-MULTI-TENANT-ARCHITECTURE.md).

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
- User accounts exist outside any single Organization. Access comes from membership and permissions.
- There is no Branch entity.

## Mandatory Isolation Rules

1. Establish the signed-in User on the server for every request.
2. Treat an Organization ID from a URL, form, cookie, or request body as untrusted until the User's access to it is verified.
3. Limit every Organization-scoped read and write to the verified Organization, including lookups by ID.
4. When an operation references other records, such as a Product or Storage, verify that they belong to the same Organization.
5. Enforce these rules in the data-access layer, not separately in each page.
6. Apply the same rules to exports, reports, background work, and cached data. Any cache key for tenant data includes the Organization.
7. Do not reveal whether a record exists in another Organization.
8. Fail closed: with no verified Organization context, return no data.

## Switching Organizations

A User with several Organizations works in one at a time. Permissions are evaluated for the active Organization and do not carry over. The selection method is part of the sub-project 01 design.

No feature may combine data from several Organizations without a new approved decision.

## Verification

Every module includes tests that attempt cross-Organization access. See [Testing Strategy](TESTING_STRATEGY.md#tenant-isolation-tests).

## Open Decisions

- PD-02: isolation mechanism and database layout
- PD-28: retention and Organization closure

See the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).
