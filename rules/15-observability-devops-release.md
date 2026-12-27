# Observability, DevOps, CI/CD, and Release Rules

## Observability

- Use structured logs with timestamps, severity, service, environment, and correlation/trace identifiers.
- Log meaningful state transitions and failures, not every internal detail.
- Never log passwords, session tokens, API keys, full payment data, or unnecessary personal information.
- Use metrics for traffic, latency, errors, saturation, queue depth, and business-critical outcomes.
- Use distributed tracing when requests cross service boundaries and tracing materially improves diagnosis.
- Include correlation IDs in API errors and background jobs without exposing internal secrets.
- Define alerts around actionable symptoms and user impact; avoid alert fatigue.
- Add dashboards and runbooks for critical production services.
- Health checks should distinguish process liveness from dependency/readiness.
- Monitor backup completion, restore checks, job failures, and deployment health.

## Configuration and environments

- Separate local, test, staging, and production configuration.
- Keep secrets out of source control and frontend bundles.
- Validate required configuration at startup and fail clearly when configuration is invalid.
- Use feature flags for risky staged rollouts when appropriate.
- Define feature-flag owners, expiry/review dates, and cleanup plans.
- Avoid environment-specific logic scattered through business code.

## CI/CD

A practical pipeline should include:
1. Dependency installation using the lockfile.
2. Formatting and lint.
3. Type checking or static analysis.
4. Unit and integration tests.
5. Build.
6. Security and dependency scanning.
7. Migration validation where applicable.
8. Artifact generation and deployment gates.
9. Post-deploy smoke tests.

- Fail the pipeline on critical checks.
- Do not make production deployment depend on a developer's local machine state.
- Keep CI permissions least-privileged.
- Protect deployment secrets and branch protection rules.
- Cache dependencies carefully without caching secrets or stale build outputs.
- Keep build artifacts traceable to a commit.

## Database operations and backups

- Use versioned migrations and review their locking and runtime impact.
- Back up data before risky changes.
- A backup is not proven until a restore has been tested.
- Define recovery point and recovery time objectives for important data.
- Keep backup access separate from ordinary application credentials.
- Document restore procedures and test them periodically.
- Do not run destructive migrations, resets, or production data fixes without explicit approval and a rollback/recovery plan.

## Deployment and release

- Prefer small, observable releases.
- Use staging or preview environments for meaningful changes.
- Verify configuration, migration order, health checks, and external integrations before release.
- Use canary or progressive rollout for high-impact changes when available.
- Define rollback or forward-fix plans before risky releases.
- Confirm post-deploy health and critical user journeys.
- Keep release notes concise and user-relevant.
- Do not claim deployment succeeded unless the platform confirms it.
- Do not deploy to production without the required human approval.

## Release evidence

Every production release should have:
- Commit or artifact reference.
- Test and build results.
- Migration summary.
- Security-impact summary when relevant.
- Known limitations.
- Deployment and rollback plan.
- Post-deploy verification result.
