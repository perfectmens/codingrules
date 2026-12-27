# Performance, Caching, and Reliability

## Measure first

- Identify the user journey and performance metric that matters.
- Establish a baseline before optimizing.
- Use representative data, network conditions, and device classes.
- Prioritize user-visible latency and reliability over micro-optimizations without measurable impact.
- Track regressions after major changes.

## Web and frontend performance

- Optimize initial rendering and the critical path.
- Set image dimensions or aspect ratios to reduce layout shift.
- Use responsive images and modern formats where supported.
- Lazy-load below-the-fold or non-critical media; do not lazy-load the primary above-the-fold asset when it delays the main content.
- Code-split large routes and rarely used functionality.
- Avoid large dependencies for small behaviors.
- Keep expensive work off the main thread when appropriate.
- Virtualize very large lists only when profiling or expected data volume justifies it.
- Avoid unnecessary re-renders and expensive computations in hot paths.
- Keep animations primarily to transform and opacity when practical.
- Use skeletons only when they improve perceived continuity and do not create misleading structure.

## Caching

- Define what is cached, the cache key, scope, freshness, invalidation, and stale behavior.
- Scope personalized data by user and tenant. Never serve one user's cached data to another.
- Use HTTP Cache-Control and ETags intentionally.
- Use stale-while-revalidate for data that can be briefly stale; avoid it for security-sensitive authorization or values where stale data could cause harm.
- Make refresh state visible when data freshness matters.
- Do not cache secrets or sensitive responses in shared caches.
- Avoid unbounded caches and define eviction/TTL policies.
- Treat cache as an optimization, not the source of truth for permissions or financial state.

## Prefetching and rendering

- Prefetch likely next routes only when intent is strong and the resource cost is reasonable.
- Hover prefetch is only a desktop enhancement; do not make it the only loading strategy.
- Avoid prefetching sensitive or user-specific content before authorization.
- Pre-render static or predictable pages when freshness and data privacy allow it.
- Use server rendering, static generation, and client rendering according to data needs and interactivity rather than dogma.

## Backend reliability

- Set timeouts for network and database calls.
- Use bounded retries with exponential backoff and jitter for transient failures.
- Do not retry permanent validation or authorization failures.
- Make side-effecting operations idempotent before retrying.
- Avoid retry storms; use circuit breakers, concurrency limits, and bulkheads where useful.
- Propagate cancellation when callers no longer need work.
- Use graceful degradation for non-critical dependencies.
- Return partial results only when the contract makes partial success explicit.
- Prevent a single failing dependency from exhausting all threads, connections, or queue capacity.

## Data and database performance

- Use query plans and query metrics to identify expensive operations.
- Add indexes for demonstrated access patterns; consider write cost and index maintenance.
- Avoid N+1 query patterns and unbounded result sets.
- Use cursor pagination for large mutable collections when stable iteration is required.
- Bound connection pools, queue concurrency, and memory usage.
- Batch operations when it reduces overhead without harming latency or transactional correctness.

## Reliability checklist

For critical paths, document:
- Timeout and retry policy.
- Idempotency behavior.
- Failure and recovery mode.
- User-visible state.
- Monitoring signal.
- Data consistency expectation.
- Operational owner or runbook.
