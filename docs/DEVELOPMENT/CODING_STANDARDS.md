# Coding Standards

These standards apply once implementation is approved. Formatting and lint configuration will be added with the project setup.

## TypeScript

1. Use TypeScript for all application code, with strict checking enabled.
2. Avoid `any`. Use `unknown` and narrow it when a type is uncertain.
3. Do not silence type errors without a comment that explains why.
4. Derive types from a single definition instead of repeating them.

## Structure

1. Organize business logic by module, matching the [roadmap](PROJECT_OVERVIEW.md#roadmap).
2. Use Route Handlers for the API and keep them thin. Do not use Server Actions. Business rules belong in shared server-side functions or services ([API Interface](SYSTEM_ARCHITECTURE.md#api-interface)).
3. Access the database only through the data-access layer.
4. Mark server-only code so that it cannot be bundled for the browser.
5. Implement each business rule once. Search for an existing implementation before adding one.
6. Do not add abstractions for requirements that have not been approved.

## Functions and Comments

1. Give every class, method, and function a short doc comment that describes its purpose.
2. Add a file-level comment where it helps explain the file's responsibility.
3. Prefer a named function over an inline one when it improves readability or reuse. Short, obvious callbacks are acceptable.
4. Explain why, not what, in comments within code.
5. Cite the rule ID when code enforces a business rule, for example `PUR-3`.

```typescript
/**
 * Returns the quantity of a purchase line that has not been allocated to a Storage.
 */
```

## Naming

1. Use the [glossary](PROJECT_OVERVIEW.md#glossary) terms: `Organization`, not `Company` or `Tenant`; `Storage`, not `Branch` or `Location`.
2. Use `PascalCase` for types and React components, `camelCase` for variables and functions, and `UPPER_SNAKE_CASE` for constants.
3. Name functions after the business action they perform.

## React and Next.js

1. Render on the server by default. Use client components only where interaction requires them.
2. Pass client components only the data they need.
3. Handle loading, empty, and error states.
4. Build accessible interfaces: semantic elements, labelled inputs, keyboard access, and sufficient contrast.

## Data and Money

1. Never use JavaScript floating-point arithmetic for money or quantities.
2. Use a database transaction when an operation writes related records.
3. Select only needed fields, and paginate lists that can grow.
4. Avoid running one query per row.

## Errors

1. Do not ignore errors.
2. Distinguish expected business errors, such as insufficient stock, from unexpected failures.
3. Follow the [Security Guidelines](SECURITY_GUIDELINES.md#errors-and-logs) for messages and logs.
