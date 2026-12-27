# Coding Rules for AI Agents

A practical, framework-aware rulebook for AI coding agents building production-quality websites, mobile apps, APIs, and full-stack SaaS products.

This repository consolidates the design, UX, engineering, security, API, testing, operations, and multi-agent practices into one source of truth. It is designed for Claude Code, Codex, Cursor, and other agents that can read Markdown project instructions.

## What this repository is

These are **decision rules**, not a requirement to apply every visual effect or engineering pattern to every project. Agents must choose the smallest set of applicable rules that satisfies the product's needs, platform constraints, accessibility requirements, and risk level.

## Start here

1. Copy or reference [AGENTS.md](AGENTS.md) from the root of your project.
2. Read the relevant files under [rules/](rules/).
3. Use the templates under [templates/](templates/) for feature specifications, architecture decisions, and pull requests.
4. Keep project-specific decisions in the project's own documentation. Do not silently change these shared rules to fit one feature.

## Rule categories

| Category | File | Use when |
|---|---|---|
| Core engineering | [00-core-engineering.md](rules/00-core-engineering.md) | Every task |
| Product, UX research and flows | [01-product-ux-research.md](rules/01-product-ux-research.md) | Discovery, requirements, user journeys |
| UX psychology | [02-ux-psychology.md](rules/02-ux-psychology.md) | Choosing interaction and persuasion patterns |
| Visual UI design | [03-visual-ui-design.md](rules/03-visual-ui-design.md) | Layout, styling, typography, visual polish |
| Design systems | [04-design-systems.md](rules/04-design-systems.md) | Tokens, components, themes, consistency |
| Interaction and motion | [05-interaction-motion.md](rules/05-interaction-motion.md) | Animations, gestures, micro-interactions |
| Navigation and responsive design | [06-navigation-responsive.md](rules/06-navigation-responsive.md) | App navigation and adaptive layouts |
| Accessibility | [07-accessibility.md](rules/07-accessibility.md) | Every user-facing feature |
| Forms, feedback and states | [08-forms-feedback-states.md](rules/08-forms-feedback-states.md) | Forms, validation, loading/error/empty/success states |
| Frontend engineering | [09-frontend-engineering.md](rules/09-frontend-engineering.md) | Components, state, rendering, browser behavior |
| API design | [10-api-design.md](rules/10-api-design.md) | HTTP APIs, webhooks, public contracts |
| Backend and data architecture | [11-backend-data-architecture.md](rules/11-backend-data-architecture.md) | Services, databases, jobs, migrations |
| Security and privacy | [12-security-privacy.md](rules/12-security-privacy.md) | Authentication, authorization, data protection |
| Testing and QA | [13-testing-qa.md](rules/13-testing-qa.md) | Unit, integration, browser and regression tests |
| Performance and reliability | [14-performance-reliability.md](rules/14-performance-reliability.md) | Speed, caching, retries, resilience |
| Observability, DevOps and release | [15-observability-devops-release.md](rules/15-observability-devops-release.md) | Monitoring, CI/CD, deployment, rollback |
| Multi-agent workflow | [16-multi-agent-workflow.md](rules/16-multi-agent-workflow.md) | Claude Code, Codex, Cursor and parallel agents |
| AI product UX | [17-ai-product-ux.md](rules/17-ai-product-ux.md) | Chat, copilots, agents and AI features |
| Data visualization | [18-data-visualization.md](rules/18-data-visualization.md) | Dashboards, charts, tables and analytics |
| GitHub repository operations | [19-github-repository-operations.md](rules/19-github-repository-operations.md) | Issues, PRs, reviews, GitHub Actions, security, releases and agent permissions |

## Templates

- [Feature specification](templates/FEATURE_SPEC.md)
- [Architecture decision record](templates/ADR.md)
- [Pull request checklist](templates/PR_CHECKLIST.md)

## Agent loading policy

- Always read `AGENTS.md` first.
- For a UI task, also read the UI, UX, design-system, accessibility, responsive, and relevant state/motion rules.
- For an API or backend task, also read API, backend/data, security, reliability, and testing rules.
- For a database or auth change, read the security rules before implementation.
- For parallel work, read the multi-agent workflow rules before spawning agents.
- Do not load every file into context by default. Load only what applies, and consult the index when unsure.

## Rule strength

- **MUST / MUST NOT**: mandatory safety, correctness, security, and compatibility requirements.
- **SHOULD / SHOULD NOT**: strong defaults; exceptions require a reason.
- **MAY**: optional technique, used only when it improves the product.

## Important

A visual technique is not automatically good UX. An animation is not automatically useful. A caching strategy is not automatically correct. Agents must explain material trade-offs, protect user data, test behavior, and avoid claiming that something was verified when it was not.
