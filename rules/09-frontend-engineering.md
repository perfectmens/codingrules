# Frontend Engineering Rules

## Architecture and boundaries

- Follow the existing framework and routing conventions before introducing a new architecture.
- Separate presentation, interaction state, domain logic, and data access where that separation improves testability and reuse.
- Keep business rules out of purely presentational components.
- Avoid giant components that own routing, fetching, business logic, forms, and rendering at once.
- Use feature-oriented modules when they improve ownership and discoverability.
- Keep shared UI primitives independent of specific product workflows where practical.
- Do not create abstractions until a real repeatable need exists.

## Components and state

- Use semantic components with explicit inputs and outputs.
- Keep state as close as practical to the components that own it.
- Lift state only when multiple parts genuinely need the same source of truth.
- Avoid duplicating derived state; compute it from canonical state.
- Model complex asynchronous or multi-step interactions with explicit states or a state machine.
- Distinguish server state, URL state, form state, and ephemeral UI state.
- Do not store secrets or sensitive personal data in local storage or client-readable storage by default.
- Clean up event listeners, subscriptions, timers, observers, and abortable requests.
- Prevent stale asynchronous responses from overwriting newer user intent.

## Data fetching and rendering

- Handle loading, error, empty, partial, stale, and success states.
- Use cancellation or request deduplication where appropriate.
- Avoid waterfalls when independent data can be fetched concurrently.
- Avoid fetching data that is not needed for the current route or user permissions.
- Validate API responses at trust boundaries when runtime safety matters.
- Keep caching behavior explicit and aligned with data freshness and privacy.
- Use optimistic updates only with rollback/conflict handling.
- Do not expose private API keys or privileged database credentials in browser bundles.
- Avoid layout shifts by reserving space for images, embeds, and asynchronous content.

## Performance

- Measure before optimizing.
- Split code at meaningful route or feature boundaries.
- Lazy-load large or rarely used features where it improves initial load.
- Optimize images with responsive sources, appropriate formats, dimensions, and loading priority.
- Avoid large dependencies for small UI effects.
- Keep main-thread work bounded; use workers for substantial CPU-heavy work where suitable.
- Virtualize very large lists only when profiling or expected data volume justifies it.
- Avoid unnecessary re-renders and expensive computations in hot paths.
- Keep animations primarily to transform and opacity when practical.
- Pre-render or prefetch only when intent, privacy, and resource cost justify it.

## Browser and platform behavior

- Use progressive enhancement for important interactions where feasible.
- Preserve expected browser behaviors such as selection, copy, back/forward navigation, and opening links.
- Use correct input types, autocomplete hints, and mobile input modes.
- Handle viewport resizing, on-screen keyboards, safe areas, orientation, and zoom.
- Avoid intercepting browser shortcuts or gestures without a strong product reason.
- Support direct navigation to routes and robust refresh behavior.
- Handle offline or failed network behavior explicitly when the product supports offline use.

## Security

- Treat all client state and client-submitted fields as untrusted.
- Enforce authentication and authorization on the server.
- Escape output according to the rendering context.
- Avoid unsafe HTML injection. If rich HTML is required, sanitize with a maintained allow-list sanitizer.
- Do not put access tokens or secrets in URLs.
- Use secure cookie and CSRF strategies appropriate to the authentication architecture.
- Avoid leaking internal errors, IDs, personal data, or sensitive response fields.

## Code quality

- Use strict typing and avoid unsafe fallbacks.
- Keep effects focused and predictable.
- Prefer explicit error handling over silent fallback behavior.
- Ensure accessible semantics are present in the component API.
- Add tests for complex state transitions and critical flows.
- Remove debug logging, unused imports, dead code, and temporary flags before completion.
