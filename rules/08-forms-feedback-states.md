# Forms, Feedback, and UI States

## Forms and data entry

- Ask only for information needed for the task.
- Group fields by meaning and task sequence.
- Use persistent labels; placeholders are examples or hints, not replacements for labels.
- Mark required and optional fields clearly and consistently.
- Use appropriate input types, autocomplete tokens, input modes, and native controls.
- Provide smart defaults only when they are safe, accurate, and easy to change.
- Autofill known information only with appropriate consent and privacy handling.
- Use input masks only when they clarify the expected format; never make valid input impossible.
- Validate on the client for fast feedback and on the server for security and correctness.
- Validate at an appropriate time: on blur, during input, or on submit depending on the field and user impact. Avoid showing errors before the user has a fair chance to respond.
- Explain constraints before submission where possible.
- Preserve form values after validation, server, or network errors.
- Prevent accidental double submission while a request is pending.
- Use multi-step forms only when grouping materially reduces complexity. Show progress, allow review, and preserve previous answers.
- Use conditional fields only when the dependency is understandable and existing values are handled safely when conditions change.
- Provide password visibility toggles, strength guidance, and password manager compatibility where relevant.
- Use one-time-code autocomplete hints where supported; provide manual entry and accessible fallback.
- Do not ask users to re-enter data the system already has permission to use.
- Confirm irreversible or high-risk actions, but avoid confirmation dialogs for routine reversible actions.

## Validation

- Client validation is for usability, not trust.
- Server validation is mandatory for all untrusted inputs.
- Check data type, requiredness, length, range, format, allowed values, ownership, and business constraints.
- Return field-specific errors using stable identifiers and human-readable guidance.
- Never reflect raw server stack traces or internal validation details to the user.
- Sanitize or encode output for its rendering context; validation alone does not prevent XSS.

## UI state model

For every asynchronous or data-driven feature, consider these states:

- Initial / idle.
- Loading / pending.
- Success / loaded.
- Empty / no results.
- Partial data / partial success.
- Validation error.
- Server error.
- Network offline / timeout.
- Unauthorized / forbidden.
- Not found / deleted.
- Disabled / unavailable.
- Stale data / refreshing.
- Cancelled.
- Retry available.

Do not show a spinner forever. Use timeouts, error boundaries, cancellation, retry, and meaningful status text where appropriate.

## Loading patterns

- Use skeleton loaders when content shape is known and a short wait is expected.
- Keep skeletons close to final content geometry to reduce layout shift.
- Use progress indicators when a known task duration or completion percentage is available.
- Do not fabricate percentage progress for an operation whose progress is unknown.
- Use optimistic UI only for reversible, low-risk actions or when rollback and conflict handling are implemented.
- Clearly communicate pending optimistic actions and revert them on failure.
- Stale-while-revalidate is appropriate for data that may be slightly stale; make freshness visible for critical or financial data.
- Preload or pre-render likely next content only when it is safe, useful, and respects privacy and resource budgets.
- Use BlurHash or similar image placeholders only when a blurred preview improves perceived loading and does not expose sensitive image content.

## Feedback

- Provide immediate acknowledgement for user actions.
- Distinguish “accepted,” “in progress,” and “completed.”
- Use toasts for brief non-blocking feedback, not for information users must read or act on.
- Make notifications dismissible where appropriate and avoid piling up more than a manageable number.
- Undo toasts must offer a real undo operation, with an honest and visible time window.
- Copy-to-check feedback must only indicate success after clipboard write succeeds.
- Do not announce decorative animation frames to screen readers.
- Use inline feedback for errors tied to a specific field or component.

## Destructive actions

- Prefer reversible deletion or soft delete where the product supports it.
- Provide Undo when restoration is safe and possible.
- For permanent or high-impact actions, clearly describe what will happen and what cannot be recovered.
- Do not use ambiguous button labels such as “OK” for consequential actions.
- Require confirmation proportional to impact; avoid confirmation fatigue for routine actions.
- Do not make an irreversible action look like an ordinary navigation control.
