# Security Guidelines

These guidelines apply to every module. Access rules are in [Authentication and Authorization](AUTHENTICATION_AUTHORIZATION.md), and isolation rules are in [Multi-Tenant Architecture](MULTI_TENANT_ARCHITECTURE.md).

## Input and Output

1. Validate all input on the server, including types, ranges, lengths, and allowed values. Client validation only improves usability.
2. Accept only expected fields. Never pass a request body straight to a database write.
3. Never accept calculated values such as totals, costs, or stock from the client as authoritative.
4. Use parameterized queries. Never build raw SQL from user input.
5. Do not render user-supplied HTML.
6. Return only the fields the interface needs.

## Secrets and Configuration

1. Never commit secrets, credentials, or environment files that contain them.
2. Never expose secrets to browser code.
3. Use separate credentials for each environment.
4. If a secret is exposed, revoke and replace it. Removing it from the code is not enough.

## Sessions and Requests

1. Use the selected authentication solution's supported session handling. Do not write custom cryptography.
2. Protect state-changing requests against cross-site request forgery.
3. Rate-limit sign-in and other sensitive or expensive operations. The mechanism is open and may depend on PD-11.

## Errors and Logs

1. Show users a safe message. Do not expose stack traces, queries, or internal identifiers.
2. Do not log passwords, session tokens, secrets, or unnecessary personal data.
3. Log authorization failures with enough context to investigate them.

## Personal Data

Customer names, phone numbers, addresses, and notes are personal data. Collect only the approved fields, restrict access by permission, and use invented data in tests.

## Dependencies

Add only approved dependencies, commit the lockfile, and review security advisories before upgrades and releases.

## Reporting a Problem

If you find a vulnerability or possible data exposure, stop related work and report it to the user with its impact. Do not test it against real data.
