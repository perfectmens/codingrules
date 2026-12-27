# Backend, Database, and System Architecture Rules

## Service architecture

- Start with the simplest architecture that meets scale, reliability, security, and team needs.
- A modular monolith is often a strong default for a new SaaS product. Split services only when independent deployment, scaling, ownership, or isolation justifies the operational cost.
- Define module boundaries around business capabilities and data ownership.
- Keep controllers/handlers thin; place business rules in tested application/domain services.
- Keep infrastructure concerns (database, queues, email, storage) behind clear interfaces when substitution or testing requires it.
- Avoid premature microservices, event buses, service meshes, and distributed transactions.
- Define timeouts and failure behavior for every external dependency.

## Database design

- Use a relational database such as PostgreSQL for transactional SaaS data unless requirements justify another store.
- Model entities and relationships explicitly.
- Use primary keys and foreign keys to preserve identity and referential integrity.
- Add uniqueness and check constraints for invariants that the database can enforce.
- Normalize transactional data to reduce update anomalies; denormalize only for measured query needs and document consistency strategy.
- Choose column types and nullability intentionally. Avoid ambiguous text fields for structured values.
- Store timestamps in a consistent timezone strategy, typically UTC, and render them in the user's locale.
- Store money in exact decimal or integer minor units, not binary floating point. Record currency explicitly.
- Use transactions for related writes that must succeed or fail together.
- Use optimistic concurrency or locking when conflicting updates are possible.
- Avoid N+1 queries; inspect generated SQL and query plans for important paths.
- Add indexes for real query patterns, joins, uniqueness, and sorting. Indexes have write and storage costs; do not index every column.
- Use composite indexes in the order appropriate to filters and sort patterns.
- Verify important indexes with query plans and representative data sizes.

## SaaS tenancy and ownership

- Decide tenancy model explicitly: shared schema with tenant IDs, schema-per-tenant, or database-per-tenant.
- Include tenant scope in every relevant query and unique constraint.
- Enforce tenant isolation in the database where possible, for example with row-level security, and also in the application authorization layer.
- Never trust a tenant ID supplied by the browser without verifying membership and permissions.
- Test cross-tenant access attempts.
- Separate platform administrator access from customer tenant roles and audit privileged actions.

## Migrations and schema lifecycle

- Store schema migrations in version control.
- Never make untracked manual production schema changes.
- Prefer backward-compatible expand/migrate/contract changes for zero-downtime deployments.
- Test migrations against representative data and realistic database versions.
- Make migrations repeatable or safely fail when the framework supports it.
- Define rollback or forward-fix plans; not every data migration can be reversed safely.
- Back up before risky changes and verify restore procedures.
- Do not remove columns or constraints until all deployed code paths stop depending on them.

## Transactions and concurrency

- Use database transactions for atomic business operations.
- Keep transactions short; do not hold locks while calling slow external services.
- Use an outbox or equivalent reliable pattern when a committed database change must trigger a message or webhook.
- Design for duplicate delivery and retry.
- Define conflict behavior for concurrent edits.
- Avoid distributed transactions unless there is a compelling, reviewed need.

## Background jobs and event processing

- Move slow or retryable work—email, exports, media processing, billing reconciliation—into background jobs when user experience or reliability benefits.
- Use durable queues for important jobs.
- Make job handlers idempotent.
- Use bounded retries with exponential backoff and jitter; classify retryable and permanent errors.
- Add dead-letter or failure review paths for exhausted jobs.
- Track job state, attempts, timestamps, and correlation IDs.
- Do not put sensitive secrets or unnecessary personal data in job payloads.
- Ensure job execution is authorized and tenant-scoped.

## Caching and data lifecycle

- Cache only when freshness, invalidation, and ownership are understood.
- Define cache key, TTL, invalidation, stale behavior, and tenant/user scope.
- Do not rely on cache as the source of truth for security decisions.
- Avoid storing sensitive data in shared caches.
- Define retention and deletion policies for personal data, logs, backups, and uploaded content.
- Support export and deletion workflows where product and legal requirements require them.

## System design and scalability

- Model critical dependencies, throughput, data volume, latency, availability, and cost before scaling architecture.
- Identify bottlenecks with measurement rather than assumptions.
- Use queues and rate limits to absorb bursts.
- Add horizontal scaling only after state and session handling are designed for it.
- Define service-level objectives for critical user journeys when the product needs operational targets.
- Make graceful degradation explicit when non-critical dependencies fail.
- Document architecture boundaries and meaningful trade-offs in ADRs.
