# AGENTS.md

<!-- keep under ~150 lines. every line is paid on every request. lint: npx agentfile-lint -->

## Commands
- install: `npm ci`
- test: `npm test`
- lint: `npm run lint`

## Rules that change behaviour
- Work only on the task in your plan. Out-of-scope files listed in the spec are read-only.
- Never edit existing tests to make them pass. Add new tests if the spec needs them.
- Every PR links its spec and fills the provenance section.

## Where things are
- `src/api/` HTTP handlers, `src/core/` business logic, `specs/` specs and plans
