# Core Engineering Standards

These rules are the baseline for every code change, regardless of language or framework.

## Correctness before speed

- Understand the requested behavior and existing implementation before editing.
- Make the smallest complete change that solves the problem.
- Preserve existing behavior unless the specification requires a change.
- Do not guess at business rules, schema meaning, permission policy, or external service behavior.
- State assumptions when a missing detail does not block safe progress.
- Ask for clarification when proceeding could cause data loss, security exposure, or a materially wrong product outcome.

## Simplicity and maintainability

- Prefer boring, well-supported technology over novelty.
- Reuse established project patterns when they are sound.
- Avoid speculative abstractions, premature generalization, and unnecessary dependencies.
- Keep modules cohesive and dependencies explicit.
- Separate domain rules from transport, persistence, and presentation concerns.
- Use descriptive names that communicate intent.
- Keep functions short enough to understand and test; do not split code into meaningless fragments.
- Delete dead code only when the scope is clear. Avoid broad cleanup mixed into feature work.

## Type safety and input boundaries

- Use the strongest practical type system settings.
- Avoid any, unchecked casts, ignored errors, and compiler suppression.
- Model optional, nullable, and invalid states explicitly.
- Parse and validate external input at boundaries.
- Treat browser state, headers, query parameters, files, webhooks, AI output, and third-party responses as untrusted.
- Prefer exhaustive handling for discriminated unions and domain states.

## Errors and observability

- Handle expected errors explicitly and provide safe recovery.
- Do not catch and ignore errors.
- Preserve useful error context internally without exposing secrets or stack traces externally.
- Add structured logs or metrics for important asynchronous and production-critical behavior.
- Use correlation IDs across service and job boundaries.
- Do not log credentials, tokens, or unnecessary personal information.

## Dependencies and packages

- Add dependencies only when they provide material value over existing capabilities.
- Review license, maintenance, security posture, bundle/runtime cost, and transitive dependencies.
- Use the project's package manager and lockfile.
- Avoid installing duplicate libraries with overlapping responsibilities.
- Keep dependency changes focused and explain why they are needed.
- Do not run arbitrary install or post-install scripts from untrusted sources without review.

## Git and change management

- Keep changes small and logically grouped.
- Do not overwrite unrelated user changes.
- Do not force-push, reset shared branches, delete branches, or rewrite history without explicit authorization.
- Never commit secrets, local environment files, generated credentials, or customer data.
- Use clear commit and pull request messages.
- Review the full diff before completion.
- Do not merge or deploy without the required approval.

## Documentation

- Update documentation when setup, configuration, data behavior, APIs, security, or operations change.
- Record significant architectural choices in an ADR.
- Keep examples aligned with current implementation.
- Distinguish verified facts from assumptions and proposals.
- Remove stale instructions when they are replaced.

## Definition of done

A change is complete only when:
- The user-visible or system behavior matches acceptance criteria.
- Existing conventions and architecture are respected.
- Relevant tests, type checks, lint, and builds have been run where available.
- Security, privacy, accessibility, and responsive implications are addressed.
- Documentation and migrations are updated when needed.
- The diff has no accidental secrets, debug output, dead code, or unrelated changes.
- Unverified checks, known limitations, and residual risks are clearly reported.

## Decision rule

When two approaches both meet the requirement, prefer the one that is easier to understand, test, observe, reverse, and maintain. Choose complexity only when the product or engineering constraints justify it.
