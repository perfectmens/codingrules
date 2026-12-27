# Design Systems and Component Architecture

## Principles

A design system is a shared language of tokens, components, patterns, documentation, and governance. It should improve consistency and speed without preventing product-specific solutions.

## Tokens

Define tokens for:
- Color roles and semantic status.
- Typography families, sizes, weights, line heights, and letter spacing.
- Spacing and layout gaps.
- Border widths, radii, and focus rings.
- Elevation and shadows.
- Motion duration and easing.
- Breakpoints and container sizes where the platform uses them.

Use semantic aliases (for example, `text-primary`, `surface-elevated`, `border-subtle`) rather than scattering raw values throughout components. Keep raw palette values in the token source.

## Components

- Build components around stable user-facing responsibilities.
- Prefer composition and slots over giant components with many unrelated boolean props.
- Define variants for meaningful semantic differences, not arbitrary one-off styling.
- Document required props, optional props, events, states, accessibility behavior, and examples.
- Support loading, disabled, focus, hover, active, error, and selected states where relevant.
- Keep component APIs predictable and typed.
- Use controlled components when the parent must own state; use uncontrolled components when local state is sufficient and the component contract makes that clear.
- Use compound components when related parts share context and a coordinated API improves ergonomics.
- Avoid creating a new component for every tiny wrapper or repeating large blocks of copied markup.

## Atomic design and composition

Atomic design (atoms, molecules, organisms, templates, pages) can be a useful organizing model. Do not force every codebase into these exact layers. Choose boundaries based on reuse, ownership, and domain responsibility.

## Themes and modes

- Support light and dark themes through semantic tokens.
- Verify contrast in every supported theme.
- Avoid hardcoding dark-mode overrides in individual features.
- Respect system preferences when appropriate and allow user choice when the product supports it.
- Document theme tokens and any platform-specific exceptions.

## Component states

Every interactive component must define:
- Default state.
- Hover state where hover exists.
- Focus-visible state.
- Pressed/active state.
- Disabled state and explanation where useful.
- Loading state if it performs asynchronous work.
- Error or validation state if it can fail.
- Selected/expanded state if it has selection or disclosure behavior.

## Documentation and governance

- Keep design tokens and component examples discoverable.
- Record breaking component API changes.
- Use visual regression tests for high-impact shared components where practical.
- Avoid silently changing a shared token if it can affect many screens.
- Introduce new tokens only when they represent a recurring semantic need.
- Remove deprecated tokens only after usage is migrated and checked.
- Keep design and code references aligned; document exceptions.

## Quality gates

Before shipping a shared component:
1. Confirm semantic HTML and keyboard behavior.
2. Check focus visibility and screen-reader name/role/state.
3. Check touch target and responsive behavior.
4. Verify all documented variants and states.
5. Test light/dark themes if supported.
6. Check reduced-motion behavior for animated components.
7. Verify no hidden state leaks between component instances.
8. Provide examples for common and edge cases.
