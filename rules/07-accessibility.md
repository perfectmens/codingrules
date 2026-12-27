# Accessibility and Inclusive Design

Accessibility is a product requirement, not a final polish pass. Apply WCAG principles—perceivable, operable, understandable, and robust—throughout discovery, design, implementation, and testing.

## Semantic structure

- Use semantic HTML elements for headings, landmarks, lists, buttons, links, forms, tables, and dialogs.
- Keep heading levels logical; do not use headings only for their visual appearance.
- Use a button for an action and a link for navigation.
- Provide accessible names for controls. Prefer visible labels; use ARIA only when native semantics are insufficient.
- Do not add redundant or contradictory ARIA roles to native elements.
- Keep reading order aligned with visual order.
- Use descriptive link and button labels. Avoid ambiguous text such as “click here.”

## Keyboard and focus

- All interactive functionality must be operable with a keyboard unless the task intrinsically requires a different input and an accessible alternative exists.
- Provide a visible focus indicator with sufficient contrast.
- Do not remove outlines without providing an equally visible replacement.
- Maintain logical focus order.
- On opening a modal dialog, move focus inside, contain focus while modal, support Escape where appropriate, and restore focus to the trigger when closed.
- Do not create keyboard traps outside intentional modal behavior.
- Support skip links for long page structures.
- Ensure custom widgets implement expected keyboard behavior and communicate current state.

## Screen readers and dynamic updates

- Associate form labels, instructions, and errors programmatically.
- Communicate selected, expanded, checked, disabled, busy, and invalid states.
- Use live regions for important asynchronous status, but do not announce every small visual update.
- Avoid moving focus unexpectedly after an update.
- Hide decorative icons from assistive technology; give meaningful images appropriate alternative text.
- Avoid using images of text for essential content.

## Color, contrast, and visual access

- Do not use color as the only signal for errors, selection, or status.
- Check text and non-text contrast against applicable WCAG success criteria.
- Support high contrast and forced-colors modes where feasible.
- Verify controls, focus rings, icons, and chart elements remain distinguishable.
- Support browser zoom and larger text without clipping or overlap.
- Do not encode information only in hover states.

## Touch, motor, and cognitive accessibility

- Provide sufficiently large and separated touch targets; WCAG 2.2 target-size criteria should guide implementation, with larger targets where practical.
- Do not require precision dragging when a button or keyboard alternative can perform the same task.
- Make time limits adjustable or extendable where the task permits.
- Allow users to pause, stop, or hide non-essential moving content.
- Avoid flashing content that may trigger photosensitive responses.
- Respect reduced-motion preferences.
- Use plain, consistent language and explain unfamiliar terms.
- Break complex tasks into manageable steps without hiding essential information.
- Avoid unexpected context changes on focus or input.

## Forms and errors

- Provide clear labels, examples, required/optional indicators, and format guidance.
- Identify errors in text and associate them with fields.
- Explain how to fix the error; do not rely on red borders alone.
- Preserve valid user input after a validation or network error.
- Summarize multiple form errors when helpful and move focus appropriately.
- Confirm destructive actions and provide undo where feasible.

## Testing

For important user journeys, test:
- Keyboard-only navigation.
- Screen reader semantics and announcements.
- Zoom and text enlargement.
- Reduced motion.
- Contrast and non-color status cues.
- Touch target size and gesture alternatives.
- Responsive reflow and orientation.

Automated accessibility scans are useful but do not replace manual testing with keyboard and assistive technologies. Do not claim WCAG conformance from a single automated scan.
