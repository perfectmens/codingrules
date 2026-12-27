# Testing, Quality Assurance, and Verification

## Testing strategy

Choose tests based on risk and behavior. A test pyramid is a useful default, not a rigid ratio.

- **Unit tests:** Validate pure functions, domain rules, formatters, and isolated state logic.
- **Integration tests:** Validate database access, service boundaries, authentication, authorization, queues, and external adapters.
- **Contract tests:** Validate API request/response compatibility and webhook/event schemas.
- **End-to-end tests:** Validate critical user journeys through the real application boundary.
- **Visual regression tests:** Protect high-impact shared components and key pages from unintended visual changes.
- **Accessibility tests:** Combine automated checks with keyboard and assistive-technology review.
- **Performance tests:** Measure important routes, queries, and critical workflows using representative conditions.
- **Security tests:** Test unauthorized access, injection boundaries, session behavior, tenant isolation, and abuse protections.

## Test quality

- Test observable behavior, not private implementation details.
- Make tests deterministic; control time, randomness, external services, and test data.
- Use isolated test data and clean up reliably.
- Avoid test order dependence and shared mutable state.
- Do not add brittle sleeps when a state or network condition can be awaited.
- Use realistic edge cases: empty values, long strings, invalid data, race conditions, repeated requests, stale data, and permission boundaries.
- Assert meaningful outcomes. A test that only checks that code ran is not useful.
- Avoid mocking the logic under test. Mock at system boundaries when appropriate.
- Keep fixtures minimal, named, and understandable.

## Regression testing

- Add a regression test when fixing a reproducible bug.
- Reproduce the failure first where feasible.
- Verify both the expected behavior and the condition that previously failed.
- Do not weaken, delete, skip, or broaden tests merely to obtain a passing run.
- If a test is flaky, investigate the cause and record any temporary quarantine with an owner and plan.

## Browser and interaction QA

For user-facing changes, verify:
- Main happy path.
- Validation and error behavior.
- Loading, empty, partial, and success states.
- Keyboard-only interaction.
- Focus placement and restoration.
- Narrow, medium, and wide layouts.
- Touch and gesture behavior where relevant.
- Reduced-motion behavior for animated interactions.
- Browser back/forward and direct URL navigation where applicable.

Use real browser automation for flows that depend on layout, focus, pointer, keyboard, network, or navigation. A static code review is not equivalent to browser QA.

## Test environments and data

- Do not run destructive tests against production data.
- Use test accounts and synthetic or anonymized data.
- Protect secrets and personal data in test logs and artifacts.
- Keep test environments sufficiently similar to production for the behavior being verified.
- Document any test requiring external services or manual setup.

## Verification reporting

When reporting completion:
- Name the commands actually executed.
- State pass/fail and relevant failures.
- Distinguish automated tests from manual checks.
- State tests that could not be run and why.
- Do not claim full coverage, production readiness, security certification, or WCAG conformance without evidence.
- Include screenshots, traces, logs, or test artifacts when the workflow supports them and they help reviewers.
