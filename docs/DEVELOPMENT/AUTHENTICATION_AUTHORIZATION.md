# Authentication and Authorization

- **Authentication** establishes who the User is. The provider and session strategy are **open** (PD-01).
- **Authorization** decides what the User may do. The model is **approved** in [ADR-003](../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md).

## Authorization Rules

1. Assign permissions directly to individual Users.
2. Do not create roles, groups, templates, or presets that act as permission bundles.
3. Scope every assignment. A permission in one Organization grants nothing in another.
4. Deny by default. A missing permission means no access.
5. Owners have full access to their own Organizations only.

## Check Order

For every protected operation, on the server:

1. Is the User signed in?
2. Does the User have access to this Organization?
3. Is the User an Owner, or do they hold the required permission in the required scope?
4. Do the target records belong to this Organization, and to a permitted Storage where that applies?

If any check fails, stop the operation.

## Where Checks Run

- Enforce checks inside the server-only data-access layer, close to the data.
- Every Server Action and Route Handler must be protected by those checks, because each can be called without visiting a page.
- Proxy (formerly middleware), layout, and page checks may improve navigation but are never sufficient on their own. This follows the official [Next.js data security guidance](https://nextjs.org/docs/app/guides/data-security).
- Hiding a button is a usability feature, not authorization.

## Owner Protection and Escalation

- Permission assignments cannot reduce an Owner's access.
- An Organization must not be left without an Owner.
- Changing permissions is itself a protected action.
- Users cannot increase their own access.

Whether a non-Owner may grant permissions, and which ones, is part of PD-03. The number of Owners and the transfer process are PD-04.

## Audit

Every permission change leaves a record. The proposed minimum content is who made the change, whose access changed, the Organization and scope, what changed, and when. Audit records cannot be edited through the application.

## Storage-Level Permissions

Storage-level scope must be considered in the sub-project 01 design, although Storages are built in sub-project 02. The permission structure should allow for it without requiring a redesign.

## Open Decisions

PD-01, PD-03, PD-04, and PD-05 in the [pending decisions register](../DECISIONS/README.md#pending-decisions-register).
