# Authentication and Authorization

- **Authentication** establishes who the User is. Passwordless email sign-in is **approved** ([PD-01](../DECISIONS/README.md#resolved)). The provider or library and the session strategy are still **open**.
- **Authorization** decides what the User may do. The model is **approved** in [ADR-003](../DECISIONS/ADR-003-DIRECT-PERMISSION-ASSIGNMENT.md).

## Authentication Methods

The system supports both methods, and a User signs in with either one (AUT-1):

| Method | How it works |
|---|---|
| Email Magic Link | A login link is sent to the User's email address. Clicking it authenticates the User. |
| Email OTP | A one-time code is sent to the User's email address. Entering it authenticates the User. |

Password-based login is excluded (AUT-2). Sign-in and invitation emails are sent through [Resend](TECHNOLOGY_STACK.md#email).

## Organization Invitations

This is the only way to join an existing Organization (ORG-9, [PD-05](../DECISIONS/README.md#resolved)):

1. An Organization Owner invites a User by email.
2. The invited User receives an invitation link at that email address.
3. The User opens the link and accepts the invitation.
4. The User completes the required confirmation.
5. The User receives access to the Organization.

There is no access before step 4 is complete (ORG-10). What the confirmation consists of is settled in the sub-project 01 design.

An invitation is valid for 7 days from the time it is sent. After that its link cannot be used, and the Owner can send a new invitation (ORG-15, ORG-16). The period is fixed: there are no extensions, automatic reminders, or configurable periods.

Rule IDs refer to [Business Requirements](BUSINESS_REQUIREMENTS.md).

## Authorization Rules

1. Assign permissions directly to individual Users.
2. Do not create roles, groups, templates, or presets that act as permission bundles.
3. Scope every permission to one Organization. It grants nothing in another.
4. Do not create separate Storage-level permissions. A permission applies across the Organization (ACC-3).
5. Deny by default. A missing permission means no access.
6. Owners have full access to their own Organizations only.

## Check Order

For every protected operation, on the server:

1. Is the User signed in?
2. Is the User a member of this Organization, or its Owner?
3. Is the User an Owner, or do they hold the required permission in this Organization?
4. Do the target records belong to this Organization?

If any check fails, stop the operation.

## Where Checks Run

- Enforce checks inside the server-only data-access layer, close to the data.
- Every Route Handler must be protected by those checks, because each can be called without visiting a page.
- Proxy (formerly middleware), layout, and page checks may improve navigation but are never sufficient on their own. This follows the official [Next.js data security guidance](https://nextjs.org/docs/app/guides/data-security).
- Hiding a button is a usability feature, not authorization.

## Owner Protection and Escalation

- The User who creates an Organization automatically becomes its Owner (ORG-11).
- Permission assignments cannot reduce an Owner's access.
- Every Organization has an Owner, and must not be left without one (ORG-8).
- Changing permissions is itself a protected action.
- Users cannot increase their own access.

Ownership Transfer is not part of the approved scope and must not be introduced.

## Audit

Whenever an Organization permission is added or revoked, record exactly these fields (ACC-5):

1. The User who performed the change
2. The Organization
3. The User whose permission was changed
4. The permission added or revoked
5. The date and time of the change

Do not extend the audit log beyond these fields.

## Open Decisions

The points that PD-01, PD-03, and PD-05 [do not cover](../DECISIONS/README.md#resolved).
