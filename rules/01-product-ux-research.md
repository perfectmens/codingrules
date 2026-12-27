# Product Strategy, UX Research, and Information Architecture

## Purpose

Design the right product behavior before polishing its appearance. The agent must understand the user, task, constraints, information structure, and measurable outcome.

## Discovery and requirements

- Identify the primary user, their goal, context of use, current workaround, and biggest friction.
- Separate user needs, business goals, technical constraints, and assumptions.
- Do not treat a stakeholder feature request as proof that users need the feature.
- Ask what success looks like. Use observable outcomes such as task completion, error rate, time-on-task, activation, or retention—not vague goals like “make it engaging.”
- Keep MVP scope focused. Use the Pareto principle as a prioritization heuristic: make frequent, high-value workflows easy to discover; do not assume the exact 80/20 split without data.
- Use Jobs To Be Done to describe the progress a user is trying to make, rather than only describing demographic personas.
- Create personas only when they capture meaningfully different needs or behaviors. Avoid fictional detail that does not affect design decisions.
- Map constraints such as device, connectivity, language, motor ability, privacy, and time pressure.

## Research methods

Choose the lightest method that answers the question:

- User interviews for motivations, vocabulary, and existing workflows.
- Contextual inquiry for understanding real-world tasks.
- Surveys for measuring patterns across a larger group; do not use them to infer deep motivations alone.
- Usability testing for observing whether people can complete realistic tasks.
- First-click testing for evaluating whether labels and hierarchy communicate where to start.
- Card sorting for discovering users' mental groupings.
- Tree testing for validating information architecture and labels.
- Analytics for understanding behavior at scale; instrument meaningful events and respect privacy.
- A/B testing for comparing alternatives when there is sufficient traffic and a clear hypothesis. Do not treat a small or noisy sample as proof.
- Heuristic evaluation for a quick expert review; do not substitute it for user evidence when user behavior is uncertain.

## User journeys and flows

- Map the end-to-end journey, including entry point, prerequisites, decisions, failure paths, completion, and follow-up.
- Distinguish a user journey (broader experience) from a task flow (steps to complete one task).
- Show alternate paths, permission boundaries, cancellation, retry, and recovery.
- Keep the primary path visible and avoid forcing users through irrelevant steps.
- Make next steps and system outcomes explicit.
- Use progressive disclosure for optional complexity, not to hide essential information or consequences.
- Prefer recognition over recall: show meaningful choices, examples, recent items, and contextual help rather than requiring users to memorize commands.
- Use familiar conventions (Jakob's Law) unless research shows that a different interaction materially improves the task.

## Information architecture

- Organize content around users' tasks and mental models.
- Create a sitemap for multi-section products and a hierarchy for nested content.
- Use labels that match users' vocabulary; avoid internal team terminology.
- Keep navigation categories mutually understandable. Avoid placing one item in several competing locations unless cross-linking is useful.
- Use breadcrumbs when users need orientation in deep hierarchies; do not add them to shallow flows by default.
- Search should have useful query behavior, filters, empty results, recent searches where appropriate, and clear result labeling.
- Support deep links for shareable or repeatable destinations when the product requires them.
- Use card sorting and tree testing to validate uncertain categories.

## UX evaluation

For every important flow, evaluate:

1. Can the user identify where to start?
2. Can the user understand the labels and available choices?
3. Is the primary action clear?
4. Can the user recover from mistakes?
5. Does the product explain what happened after an action?
6. Does the flow work with keyboard, touch, assistive technology, and narrow screens?
7. Does the interface preserve progress when interrupted where feasible?

## Deliverables for a substantial feature

Create or update:
- A short problem statement and intended outcome.
- Target users and key use cases.
- User journey or task flow.
- Information architecture changes.
- Acceptance criteria, including failure and empty paths.
- Research evidence or clearly labeled assumptions.
- Measurement plan for significant product changes.

Do not fabricate research findings, user quotes, analytics, or test results. State when a decision is based on a hypothesis.
