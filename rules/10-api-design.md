# API Design and HTTP Contract Rules

## Resource design

- Model URLs around resource nouns, not action verbs: use /orders rather than /getOrders.
- Prefer plural collection names for consistency.
- Use nested resources only when the parent-child relationship is meaningful and stable.
- Avoid deep URL nesting; use query parameters for filtering, sorting, and search.
- Use HTTP methods according to their semantics: GET reads, POST creates or initiates non-idempotent operations, PUT replaces, PATCH partially updates, DELETE removes.
- GET requests must not cause business side effects.
- Keep endpoints consistent in naming, casing, and resource identity.

## Versioning and compatibility

- Define an explicit versioning strategy before public clients depend on the API. URL versioning such as /v1 is a practical option.
- Treat removing or renaming a field, changing its meaning, or tightening validation as potentially breaking.
- Prefer additive, backward-compatible changes: optional fields, new endpoints, and documented deprecation periods.
- Never silently change units, enum meanings, date semantics, default sorting, pagination behavior, or authorization behavior.
- Document deprecation and migration timelines.
- Maintain compatibility tests for supported client versions when the API is public or widely consumed.

## Collection behavior

- Paginate large collections. Never return unbounded data by default.
- Prefer cursor pagination for mutable or large datasets where stable traversal matters.
- Use stable sort keys and opaque cursors; document pagination consistency semantics.
- Set reasonable maximum page sizes.
- Support filtering and sorting through validated query parameters rather than creating an endpoint for every combination.
- Reject unsupported filter and sort fields rather than interpolating user input into database queries.
- Include useful metadata such as next cursor or has-more state. Avoid expensive total counts unless needed.

## Status codes

Use status codes to express the actual result:
- 200 for a successful read or update with a response body.
- 201 for successful resource creation; include a resource location where appropriate.
- 202 when work has been accepted but is not complete.
- 204 for successful operations with no response body.
- 400 for malformed or invalid requests.
- 401 when authentication is missing or invalid.
- 403 when the authenticated principal lacks permission.
- 404 when the resource does not exist or is intentionally hidden under the API's privacy policy.
- 409 for state conflicts.
- 422 for semantically invalid content when the API convention uses it.
- 429 for rate limiting.
- 500 for unexpected server failures.
Do not return 200 for failed operations. Do not expose internal stack traces.

## Standard error contract

Use one predictable error envelope across endpoints. A recommended shape is:

```json
{
  "code": "ORDER_NOT_AVAILABLE",
  "message": "This order is no longer available.",
  "details": [],
  "traceId": "request-correlation-id"
}
```

- Keep machine-readable codes stable.
- Keep user-safe messages separate from internal diagnostics.
- Return field-level details for validation errors where useful.
- Include a correlation or trace identifier, not secrets or stack traces.
- Document the schema in OpenAPI.

## Idempotency and retries

- Use idempotency keys for retryable operations that create side effects, especially payments, orders, and job submissions.
- Scope keys to the authenticated actor and operation; store the outcome and enforce a documented retention window.
- Repeating the same key and same request must not repeat the side effect.
- Detect key reuse with a materially different request and return a conflict.
- Do not assume every POST is safe to retry.
- Make webhook consumers and background job handlers idempotent too.

## Authentication, authorization, and rate limits

- Use established authentication standards and libraries, such as OAuth 2.0 / OpenID Connect or appropriately scoped bearer tokens, for the use case.
- Never invent cryptography or roll your own password/token protocol.
- Authenticate the caller and authorize each requested action and resource separately.
- Apply rate limits to sensitive and expensive endpoints; return 429 and useful Retry-After information.
- Publish rate-limit headers where appropriate, such as limit, remaining, and reset/retry information.
- Avoid revealing whether sensitive accounts exist through inconsistent responses.

## Caching and conditional requests

- Use Cache-Control deliberately according to data sensitivity and freshness.
- Use ETags and conditional requests when they reduce transfer or help prevent lost updates.
- Do not cache personalized or sensitive responses in shared caches unless the cache key and directives are proven safe.
- Use validators consistently and document conditional update behavior.

## API gateway and request conventions

- Add an API gateway when centralized routing, authentication enforcement, rate limiting, request shaping, observability, or version routing materially reduces duplication across services.
- Keep business authorization and domain validation in the owning service; a gateway is not a replacement for resource-level checks.
- Avoid introducing a gateway for a small single-service product without a concrete need.
- Keep API requests stateless where the API architecture permits; do not depend on hidden server memory for request correctness.
- Define accepted content types, response formats, date/time formats, identifier formats, and request size limits.
- Use request/correlation IDs consistently across gateway, service, job, and logs.

## Webhooks and asynchronous jobs

- Sign webhooks and verify signatures with timing-safe comparison.
- Include event IDs, timestamps, versioned event schemas, and documented retry behavior.
- Deliver webhooks at least once when appropriate; consumers must deduplicate.
- Do not assume webhook delivery order unless guaranteed.
- For long-running operations, return 202 with a job/resource ID and a status endpoint or event mechanism.
- Document cancellation, timeout, failure, and retry semantics.
- Keep job results authorized to the user or service that submitted the job.

## OpenAPI and contract-first practice

- Maintain OpenAPI documentation for APIs used by other teams, clients, or external developers.
- Define request/response schemas, authentication, error responses, pagination, examples, and deprecation.
- Validate implementation against the contract in CI when practical.
- Treat the spec as a maintained contract, not a one-time generated artifact.
- Update client types or SDKs when the contract changes.

## Additional API quality practices

- Define request size limits and timeouts to protect service capacity.
- Use consistent date/time, currency, identifier, and enum representations.
- Separate transport-level errors from domain-level outcomes.
- Avoid leaking whether a sensitive resource exists when the security model requires uniform responses.
- Document ordering and consistency guarantees for collection and event APIs.

## API design review checklist

- Are resource names and methods clear?
- Are request and response schemas explicit?
- Are validation and authorization performed server-side?
- Are errors predictable?
- Is pagination bounded?
- Are retries safe?
- Are rate limits and cache rules documented?
- Are breaking changes managed?
- Are webhooks and async jobs verifiable and observable?
- Is the contract discoverable?
