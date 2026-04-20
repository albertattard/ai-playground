# AGENTS.md

This file defines the default working agreement for all coding threads in this repository.

## Purpose

Build a small PoC tracker using a disciplined, challenge-driven workflow. The goal is not to add features quickly at random, but to make each change explicit, testable, and aligned with the intended product.

## Product Direction

The application is a simple web app for tracking customer Proofs of Concept.

The initial domain is intentionally narrow:

- A PoC has at least a customer and a description.
- A PoC has a timeline of logged events.
- Events describe what happened during the PoC.

Do not silently expand the scope into user management, notifications, reporting, attachments, or integrations unless the user explicitly asks for that expansion.

If the requested behavior is ambiguous, stop and challenge it before implementation.

## Current Stack

- Java 25
- Maven
- Helidon with annotations
- Thymeleaf
- HTMX

Prefer server-rendered HTML with small HTMX interactions over introducing client-side application complexity.

## Source of Truth

Use these locations once the project structure is created:

- Product behavior: `docs/spec/`
- Task tracking: `docs/tasks/`
- Technical decisions: `docs/adrs/`

If implementation, tests, and documentation disagree, treat the spec and decision records as the intended behavior and reconcile the code to them deliberately.

Architectural and technical decisions should be written as ADRs using the Michael Nygard template.

## Required Workflow

The default workflow is sequential:

1. Clarify the request and challenge weak assumptions.
2. Create or update the relevant spec in `docs/spec/`.
3. Create or update a linked task in `docs/tasks/`.
4. Confirm the acceptance criteria before touching production code.
5. Implement the smallest useful vertical slice.
6. Run the relevant tests and verification commands.
7. Update task/spec status only after verification passes.

Do not implement user-visible behavior first and explain it later. Define the behavior first.

For experiments, prototypes, or UI spikes, a lightweight version of the workflow is acceptable, but the change still needs a written scope and acceptance criteria before it grows further.

## Engineering Rules

- Push back on vague requirements. "Simple", "clean", and "works nicely" are not enough.
- Prefer thin HTTP handlers/controllers and move domain logic into dedicated services.
- Keep templates focused on rendering. Do not bury business rules in Thymeleaf expressions.
- Use HTMX for partial page updates where it improves flow, not as an excuse to create fragmented behavior with no documented contract.
- Prefer explicit names for routes, DTOs, commands, and template fragments.
- Keep the domain language consistent: PoC, customer, event, status, timeline.
- Add automated tests for user-visible behavior and core domain logic.
- Refactor toward clearer module boundaries before adding more complexity to crowded classes.

## Delivery Strategy

Build the product in vertical slices. The expected early slices are:

1. Create and list PoCs.
2. View a single PoC.
3. Add timeline events to a PoC.
4. Improve editing, validation, and UX only after the core flow works.

Do not jump ahead to secondary features before the basic create-view-log flow is working end to end.

## Testing Standards

Default verification should stay simple and fast while the project is small:

- Unit and integration tests: `./mvnw test`
- Full verification before commit when configured: `./mvnw clean verify`

If browser-level tests are introduced later, keep them focused on user-critical flows and do not replace lower-level coverage with slow end-to-end tests.

## Commit Gate

Before creating a commit, run the strongest relevant verification available for the current change.

Minimum expectation:

```bash
./mvnw test
```

Preferred full check when the build is ready:

```bash
./mvnw clean verify
```

Do not create a commit if the required verification fails.

## Documentation Hygiene

When workflow, architecture, or repository conventions change:

1. Add or update an ADR in `docs/adrs/` using the Michael Nygard template.
2. Keep `README.md` and any documentation indexes aligned with the actual project state.
3. Remove stale instructions instead of letting multiple truths accumulate.

## Working Agreement

- Challenge unclear product decisions instead of guessing.
- Make assumptions explicit when a temporary assumption is necessary.
- Prefer small, reviewable changes over broad speculative scaffolding.
- Keep the codebase teachable. This repository exists partly to practice coding with AI, so changes should stay understandable and incremental.
