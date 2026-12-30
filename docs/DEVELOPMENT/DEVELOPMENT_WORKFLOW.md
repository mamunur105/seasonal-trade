# Development Workflow

These rules are mandatory for every contributor, including AI coding agents.

## Before Starting Work

1. Read the [root README](../../README.md) and this page.
2. Read the module's README and the ADRs it links to.
3. Check the [pending decisions register](../DECISIONS/README.md#pending-decisions-register) for anything the task depends on.
4. Check the working tree for existing changes that must be preserved.

## Decision Governance

1. Follow approved business and architecture decisions.
2. AI agents must not independently change approved business rules or architecture.
3. If a requirement conflicts with an approved decision, **stop and report the conflict**.
4. Analyze the impact before proposing a change.
5. Obtain explicit user approval before changing an accepted decision.
6. Do not treat a proposal, assumption, or lack of objection as approval.

When reporting a conflict, include the request, the decision it conflicts with, the impact, the options, and a recommendation.

## Module Workflow

Every module follows these steps in order:

| # | Step | Result |
|---|---|---|
| 1 | Requirement Analysis | Confirmed scope and resolved open questions |
| 2 | Technical Design | Components, data flow, permissions, and error handling |
| 3 | Database Design | Entities, constraints, and migration approach |
| 4 | Implementation Plan | Ordered, testable tasks |
| 5 | **User Approval** | Explicit approval of steps 1 to 4 |
| 6 | Implementation | Code that follows the approved plan |
| 7 | Automated Testing | Passing unit and business rule tests |
| 8 | Integration Testing | Passing database, isolation, and authorization tests |
| 9 | Review and Verification | Evidence that requirements are met |
| 10 | Documentation Update | Current module status, decisions, and guides |

**Do not begin implementation before the user approves the design and implementation plan.**

If implementation shows that the approved design must change, stop and return to step 5.

## Code Quality

- Use TypeScript consistently, and follow established Next.js and Prisma practices.
- Keep business logic modular, and avoid duplicating it.
- Validate all input on the server.
- Never trust client-side authorization checks.
- Enforce tenant isolation at the server and data-access layer.
- Write meaningful automated tests.
- Document classes, methods, and functions with short doc comments, and add a file-level comment where applicable.
- Avoid unnecessary inline functions when a named function is clearer.

Details are in [Coding Standards](CODING_STANDARDS.md), [Security Guidelines](SECURITY_GUIDELINES.md), and [Testing Strategy](TESTING_STRATEGY.md).

## Git Rules

1. Never commit, push, stage, or switch branches without explicit user permission.
2. Never overwrite unrelated user changes.
3. Avoid destructive commands.
4. Keep changes limited to the requested task.

Permission for one Git action does not extend to later ones.

## Definition of Done

- [ ] The approved scope is complete, with nothing unapproved added
- [ ] Required tests pass, and the results have been reported
- [ ] Tenant isolation and authorization tests are included
- [ ] No accepted decision has been changed without approval
- [ ] Documentation follows the [Documentation Rules](DOCUMENTATION_RULES.md)
- [ ] Known problems and unfinished work have been reported
