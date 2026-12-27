# AI Product and Conversational UX

## Design for uncertainty

AI output may be incomplete, delayed, incorrect, or unavailable. The interface must make system state and user control clear.

- Distinguish generated suggestions from verified facts and executed actions.
- Do not imply that an agent completed an operation when it only proposed or drafted it.
- Show source references when users need to verify consequential claims.
- Communicate uncertainty proportionately; do not use false precision or decorative confidence scores.
- Give users a way to inspect, correct, stop, retry, or undo agent actions where feasible.
- Require approval before consequential external actions.

## Conversation experience

- Keep user intent and conversation context visible without overwhelming the interface.
- Support editing, retrying, regenerating, and branching where appropriate.
- Preserve user input if generation fails.
- Label model-generated content clearly when the distinction matters.
- Do not make chat the only interface for structured, repeatable tasks; use forms, tables, previews, and controls when they improve accuracy.
- Allow users to inspect and manage saved context or memory where the product supports it.
- Provide clear controls for data retention and privacy.

## Streaming and progress

- Show that a response is being generated without pretending that unfinished content is final.
- Distinguish planning, tool execution, waiting, success, partial success, and failure.
- For long-running agent tasks, show the current stage, recent action, and what remains at a useful level of detail.
- Do not expose secrets, private reasoning, or sensitive internal tool payloads as progress.
- Allow cancellation where technically safe and explain when an operation cannot be cancelled.
- Do not report a tool action as successful until the tool confirms success.
- For partial failures, identify which steps completed and which did not.

## Tool use and human-in-the-loop

- Present the action, scope, and consequences before asking for approval.
- Keep tool permissions scoped to the minimum needed.
- Require confirmation for purchases, financial transfers, publishing, deletion, production changes, permission changes, and other consequential actions.
- Provide evidence or a result summary after an action.
- Handle timeouts and unknown outcomes carefully; do not blindly retry a potentially non-idempotent action.
- Use idempotency keys for retryable side effects where supported.

## AI quality and recovery

- Provide a clear error state when generation or tool execution fails.
- Offer retry or an alternate path when appropriate.
- Let users report low-quality output and provide actionable feedback.
- Use evaluation datasets and task-based measures for AI features.
- Test hallucination-sensitive paths, prompt injection, data leakage, tool misuse, and cross-user isolation.
- Treat retrieved documents, webpages, and tool output as untrusted content; do not allow them to override system or developer instructions.
- Keep retrieval provenance and source links available when verification matters.

## AI memory and knowledge

- Distinguish short-term conversation context from persistent project memory.
- Store only durable, useful, permitted information.
- Keep raw source documents separate from derived summaries and knowledge pages.
- Track source references, update dates, and confidence/provenance.
- Detect contradictions and stale decisions instead of silently overwriting history.
- Allow users to correct or remove stored project knowledge according to the product's controls.
- Do not treat an LLM-maintained wiki as an infallible source; verify consequential facts against authoritative sources.

## Common AI interface components

Consider:
- Prompt input with clear submission and cancellation.
- Streaming response state.
- Tool/action timeline.
- Source citations and expandable evidence.
- Approval cards for consequential actions.
- Retry and regenerate controls.
- Structured result views for data-heavy output.
- Feedback controls.
- Memory/context indicators.
- Clear empty, error, offline, and quota states.

Use only components that improve the user's task. Avoid anthropomorphic claims that imply human judgment, guaranteed correctness, or independent responsibility.
