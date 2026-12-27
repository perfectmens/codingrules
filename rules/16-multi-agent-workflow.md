# Multi-Agent Coding Workflow and Agent Skills

## Goal

Use multiple agents to reduce cycle time and improve independent review without increasing coordination cost, duplicated work, or context bloat.

## Orchestration model

Use one orchestrator as the owner of scope, decomposition, integration, and final reporting. Specialized agents may include:

- **Product/UX agent:** requirements, personas, journeys, UX acceptance criteria, interface behavior.
- **Architecture agent:** module boundaries, data model, API contracts, risks, ADRs.
- **Frontend agent:** components, responsive layouts, accessibility, client state.
- **Backend agent:** APIs, database, authorization, queues, integrations.
- **QA agent:** independent test design, browser validation, regressions.
- **Security reviewer:** threat analysis, permission boundaries, data exposure, dependency risks.
- **Release agent:** CI status, PR evidence, rollout, rollback, release notes.

Do not spawn every role for every task. Use the smallest team appropriate to scope and risk.

## Bounded delegation contract

Every delegated task must include:
- Objective and user outcome.
- Relevant specification and acceptance criteria.
- Exact files or module ownership.
- Explicit files that must not be modified.
- Existing conventions and relevant rule files.
- Expected output format.
- Required tests and evidence.
- Dependencies and coordination points.
- Stop condition for uncertainty or scope expansion.

The orchestrator must review delegated changes; agent self-approval is not sufficient.

## Parallelization rules

Parallelize tasks only when they can be separated by file/module ownership or independent analysis.

- Use separate Git branches or worktrees for concurrent code changes.
- Do not allow multiple agents to edit the same working tree or same files concurrently.
- Define shared interfaces before parallel frontend/backend implementation.
- Freeze or version API contracts before consumers build against them.
- Keep commits focused and branch ownership explicit.
- Integrate frequently enough to expose incompatibilities early.
- Rebase or merge only with awareness of concurrent work.
- Run the full relevant test suite after integration.
- Never merge unreviewed generated code automatically.

## Review and verification

- Use an independent reviewer for security-sensitive, complex, or cross-cutting changes.
- Ask reviewers to inspect the diff and tests, not only the agent's summary.
- Review for correctness, data loss, authorization, error handling, accessibility, performance, and maintainability.
- Require evidence for claims such as “tested,” “secure,” or “production-ready.”
- A second agent can still share the same model blind spots; combine automated tests, static analysis, browser testing, and human judgment.

## Avoid duplicate responsibilities

Use clear ownership:
- Product discovery and workflow planning: one primary owner.
- Code implementation: one owner per file/module.
- Code review: reviewer independent from implementation when practical.
- Browser QA: QA owner, with implementation agent fixing confirmed defects.
- Release: release owner, with human approval for production.
- Knowledge updates: one designated wiki maintainer or orchestrator.

Do not run multiple full code-review packs on every trivial change. Avoid repeated planning, duplicate test suites, and competing architectural opinions without a decision process.

## Gstack, Pstack, Mstack, and LLM Wiki roles

These names describe complementary ideas and are not required dependencies:

- **Gstack-style workflow:** product questioning, engineering review, browser QA, release preparation, and review evidence.
- **Pstack-style engineering discipline:** rigorous implementation, small changes, specification-first work, testing, architecture judgment, and avoiding unnecessary code.
- **Mstack-style skills:** small, composable, reusable instructions for domain modeling, triage, specification, implementation, and architecture improvement.
- **LLM Wiki / Astack-style knowledge:** a maintained, linked knowledge base derived from source documents, code, decisions, and project history.

Use the actual tool's current documentation for installation and host compatibility. Do not assume plugin commands, skill names, or configuration paths are interchangeable across Claude Code, Codex, Cursor, or other hosts.

## Shared project context

Maintain one source of truth for:
- Product requirements and acceptance criteria.
- Domain glossary.
- Architecture diagrams and ADRs.
- API schemas and migration history.
- Security and operational decisions.
- Known risks and open questions.

Agents must read relevant project context before making cross-cutting changes. Update durable knowledge after significant decisions; do not dump every transient thought into project memory.

## Agent prompts should require

1. Inspect repository conventions before editing.
2. Read applicable rule files.
3. State a short plan for non-trivial work.
4. Make bounded changes.
5. Add or update tests.
6. Run relevant verification.
7. Report changed files and evidence.
8. List unverified items and risks.
9. Avoid unrelated refactoring.

## Human approval gates

Require human review for:
- Production deployment.
- Destructive data operations.
- Permission/authentication model changes.
- Payment and billing behavior.
- Secret rotation or credential scope changes.
- Public API breaking changes.
- Material privacy or retention changes.
- Expensive infrastructure changes.

## Success measures

Evaluate multi-agent workflows with:
- Lead time from accepted spec to verified release.
- Escaped defect rate.
- Rework and conflict rate.
- Test reliability.
- Review findings per change.
- Token/tool cost per accepted change.
- Human intervention required.

Do not use agent count or generated lines of code as success metrics.
