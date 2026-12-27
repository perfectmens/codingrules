# Coding Rules Category Map

This file is a compact taxonomy for agents and maintainers. Detailed rules live in the linked files under rules/.

## UI — Visual and interaction layer

- Visual language, hierarchy, grids, typography, color, imagery, layout: [03 Visual UI Design](rules/03-visual-ui-design.md)
- Tokens, themes, component libraries, variants, composition: [04 Design Systems](rules/04-design-systems.md)
- Motion, transitions, gestures, micro-interactions: [05 Interaction and Motion](rules/05-interaction-motion.md)
- Navigation, mobile patterns, responsive/adaptive layouts: [06 Navigation and Responsive](rules/06-navigation-responsive.md)
- Component implementation and browser behavior: [09 Frontend Engineering](rules/09-frontend-engineering.md)

## UX — User needs and behavior

- Discovery, research, personas, user journeys, information architecture: [01 Product UX and Research](rules/01-product-ux-research.md)
- Behavioral principles, cognitive load, decision making, attention, trust, motivation, Gestalt: [02 UX Psychology](rules/02-ux-psychology.md)
- Accessibility and inclusive interaction: [07 Accessibility](rules/07-accessibility.md)
- Forms, validation, loading, empty, error, success, undo: [08 Forms and UI States](rules/08-forms-feedback-states.md)
- AI conversations, tool use, human approval, memory: [17 AI Product UX](rules/17-ai-product-ux.md)

## API — Contracts and service boundaries

- HTTP methods, resources, versioning, pagination, status codes, error envelopes, idempotency, caching, webhooks, async jobs, OpenAPI: [10 API Design](rules/10-api-design.md)
- Backend boundaries, database schema, tenancy, migrations, jobs, transactions, system architecture: [11 Backend and Data Architecture](rules/11-backend-data-architecture.md)

## RULES — Engineering governance

- Universal instructions and definition of done: [AGENTS.md](AGENTS.md)
- Core principles: [00 Core Engineering](rules/00-core-engineering.md)
- Security, privacy, secrets, authentication, authorization: [12 Security and Privacy](rules/12-security-privacy.md)
- Tests, QA, regression, browser verification: [13 Testing and QA](rules/13-testing-qa.md)
- Performance, caching, retries, reliability: [14 Performance and Reliability](rules/14-performance-reliability.md)
- Logging, metrics, tracing, CI/CD, backups, deploy and rollback: [15 Observability and Release](rules/15-observability-devops-release.md)
- Agent orchestration, delegation, isolation, review, knowledge: [16 Multi-Agent Workflow](rules/16-multi-agent-workflow.md)
- Charts, dashboards, analytical integrity: [18 Data Visualization](rules/18-data-visualization.md)

## Precedence

1. Applicable laws, platform requirements, and host-level safety instructions.
2. Explicit user requirements and approved product decisions.
3. Project-specific architecture and security decisions.
4. Root AGENTS.md.
5. Relevant category rules.
6. Optional patterns and stylistic preferences.

A lower-level rule must not silently override a higher-level constraint. If two project rules conflict, stop, describe the conflict, and ask the project owner or record a reviewed decision.
