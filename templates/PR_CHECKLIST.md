# Pull Request Checklist

## Summary
- What changed:
- Why:
- User or system impact:

## Scope
- [ ] Change matches the approved specification.
- [ ] No unrelated refactor or generated artifact is included.
- [ ] Backward compatibility was considered.

## Code quality
- [ ] Existing conventions and types are followed.
- [ ] Error handling is explicit.
- [ ] No debug code, unused code, or accidental files remain.
- [ ] Dependencies added are necessary and reviewed.

## UI/UX (when applicable)
- [ ] Visual hierarchy and responsive layouts checked.
- [ ] Loading, empty, error, disabled, and success states handled.
- [ ] Keyboard and focus behavior checked.
- [ ] Contrast and accessible names checked.
- [ ] Reduced-motion behavior checked.
- [ ] Gestures have non-gesture alternatives.

## API/data (when applicable)
- [ ] API schema and documentation updated.
- [ ] Status codes and error envelope are consistent.
- [ ] Pagination/filtering is bounded and validated.
- [ ] Side effects are idempotent where retries are possible.
- [ ] Migrations are versioned and reviewed.
- [ ] Tenant/resource authorization is enforced server-side.

## Security and privacy
- [ ] No secrets or sensitive data are exposed.
- [ ] Inputs are validated server-side.
- [ ] Output is escaped/sanitized for its context.
- [ ] Authentication and authorization checks are tested.
- [ ] Rate limiting and abuse controls considered.
- [ ] Logging does not expose secrets or unnecessary personal data.

## Verification evidence
- [ ] Unit tests run.
- [ ] Integration/contract tests run where relevant.
- [ ] Browser/E2E tests run where relevant.
- [ ] Type check, lint, and build run.
- [ ] Security/accessibility checks run where relevant.
- [ ] Commands and results are listed below.

## Operations
- [ ] Monitoring/logging updated where necessary.
- [ ] Backup/restore and rollback impact considered.
- [ ] Feature flags and configuration documented.
- [ ] Deployment steps and risks documented.

## Evidence and notes
Commands executed:
- 

Known limitations / unverified items:
- 

Screenshots, traces, or relevant artifacts:
- 
