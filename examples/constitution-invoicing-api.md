# Invoicer Constitution

## Core Principles

### I. Small Changes

Each change MUST serve one purpose and touch only what that purpose requires. Unrelated refactoring, renaming or reformatting MUST go in a separate change.

Rationale: small changes can be reviewed fully and reverted safely.

### II. Tested Changes

Every change in behavior MUST come with a test that fails without the change and passes with it. A bug fix MUST include a test that reproduces the bug. `node --test` MUST pass before a change is merged.

Rationale: a test is the evidence that a change does what it claims and breaks nothing covered.

### III. Stable API and Answers

The existing HTTP API and its answers MUST stay as they are. For existing requests, this covers:

- paths, methods and `Authorization: Bearer <api key>` authentication;
- accepted request bodies;
- status codes, response field names, types and values, and error messages.

New behavior MUST be additive: existing requests MUST receive the same answers as before. A change that touches request handling or invoice rules MUST have tests showing that the affected answers are unchanged; where none exist, they MUST be written against the current behavior first.

Rationale: business customers call this API, and their integrations depend on its current answers.

### IV. No New Dependencies Without a Reason

A new dependency, runtime or development, MUST NOT be added without a written reason in the feature plan or pull request. The reason MUST say what it provides and why Node.js built-ins or a small amount of project code are not enough.

Rationale: each dependency adds upkeep and security exposure.

## Technical Constraints

- The service runs on Node.js 24 with no framework and no build step.
- Data is stored in SQLite through `node:sqlite`.
- `src/server.js` answers HTTP, `src/invoices.js` holds the rules, `src/db.js` opens the database.
- Each API key belongs to one account. A request MUST NOT read or change another account's data.

## Development Workflow

- A feature plan MUST state any effect on existing API answers and any new dependency.
- Review MUST check each change against the four core principles before it is merged.

## Governance

This constitution takes precedence over other development practices in this project.

- **Amendments**: made by a reviewed change to this file that states the reason. An amendment that allows an existing API answer to change MUST also say how affected customers are handled.
- **Versioning**: semantic. MAJOR removes or redefines a principle, MINOR adds a principle or materially expands guidance, PATCH clarifies wording.
- **Compliance**: every plan and review MUST verify compliance. Any exception MUST be written down with its reason and approved in review.

**Version**: 1.0.0 | **Ratified**: 2027-01-01 | **Last Amended**: 2027-01-01
