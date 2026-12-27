# Interaction Design, Motion, and Micro-interactions

## Core principles

- Animation must communicate state, causality, hierarchy, continuity, or feedback. Decorative motion is optional; comprehension is mandatory.
- Prefer short, interruptible, predictable motion. Never block a critical task behind a long animation.
- Use consistent duration and easing tokens. A small action may use a fast transition; a large spatial transition may need more time. Do not apply one duration to everything.
- Use spring motion when a physical, responsive feel is useful. Tune damping and stiffness to avoid uncontrolled bounce.
- Make motion follow input and state. Do not play an animation that implies success before the operation succeeds.
- Respect the prefers-reduced-motion preference. Replace non-essential movement with fades or immediate state changes. Do not remove essential feedback.
- Keep focus, selection, and state correct when animations are interrupted or reversed.
- Test on low-powered devices and with touch, mouse, keyboard, and assistive technology as relevant.

## Interaction patterns

Use the following as a pattern catalog. Implement only where the interaction improves clarity or task efficiency.

1. **Toggle squash:** A toggle thumb may briefly stretch while moving and settle with a subtle spring. The final on/off state must remain unmistakable.
2. **Hold to confirm:** Show continuous progress while the pointer or touch is held. Cancel immediately on release, pointer cancellation, focus loss, or interruption. Provide a keyboard-accessible equivalent and a clear accessible label.
3. **Magnetic button:** A button may move slightly toward a pointer on pointer-capable devices. Limit movement, preserve hit testing, disable on touch and reduced motion, and never make the control evade the user.
4. **Tap pill glide:** A selected tab indicator may stretch and glide between tabs. Keep selected state and focus state synchronized.
5. **Skeleton handoff:** Transition placeholder to real content without large layout shifts. Keep geometry close to expected content and avoid excessive shimmer.
6. **Button to progress:** Transform a submitted action into progress and then success/failure only when backed by real operation state. Preserve an accessible status announcement.
7. **Origin-aware menu:** Animate a menu from its trigger or pointer origin, while keeping focus management, escape-to-close, and sensible placement.
8. **Search expand:** Expand a search icon into an input without losing focus or keyboard access. Provide a close/clear action and restore focus appropriately.
9. **Velocity tilt:** A draggable card may tilt based on drag velocity. Clamp rotation, respect reduced motion, and ensure content remains readable.
10. **Liquid heart:** A like control may animate its fill. Expose the actual pressed/liked state programmatically and never make the animation the only feedback.
11. **Shared-element morph:** Transition a shared card or image into a detail view when identity and layout continuity are preserved. Provide a non-animated fallback.
12. **Rubber-band overscroll:** Use only where native platform behavior or a deliberate scroll container supports it. Do not fight browser-native scrolling.
13. **Staggered list cascade:** Stagger a small number of newly inserted items. Avoid long cascades for large lists or repeated navigation.
14. **Spring detent scrubber:** Snap a timeline or slider to meaningful chapter points. Provide keyboard increments and visible labels.
15. **Directional tab slide:** Slide tab content according to navigation direction only when direction is meaningful and predictable.
16. **Toast swipe and stack:** Allow dismissible notifications to stack without obscuring critical controls. Support keyboard dismissal and accessible announcements.
17. **Accordion reveal:** Animate height or grid rows without clipping content, focus, or screen-reader visibility. Respect reduced motion.
18. **Copy-to-check morph:** Show a checkmark only after the copy operation reports success; include a text status and timeout.
19. **Parallax header collapse:** Collapse a large header as content scrolls. Keep the title available and avoid excessive scroll-linked work.
20. **Undo countdown ring:** Show an accurate undo window. Do not expire earlier than displayed; make undo reachable by keyboard and assistive technology.

## Additional motion patterns

- 3D card flip: use only when front/back content is understandable and both sides remain accessible.
- Drag and drop: support keyboard alternatives and clear drop targets.
- Cursor spotlight / trail: decorative only; disable on touch and reduced motion, and never obscure text.
- Liquid morph: keep shape motion subtle and non-essential.
- Swipe card stack: provide explicit buttons and keyboard alternatives for swipe-only decisions.
- Count-up animation: use for non-critical emphasis. Expose the final value to assistive technology, not every intermediate frame.
- Scroll-triggered reveal: content must remain available if JavaScript or animation fails.
- Marquee: avoid moving essential text; pause controls and reduced-motion behavior are required.
- Flip counter: ensure the final number is readable without animation.
- Image reveal mask: do not delay access to meaningful image content.
- Cursor trail and magnetic dock: decorative enhancements, never required for interaction.
- Swipe-to-delete: provide an explicit delete action and an undo/recovery path.
- Pull-to-refresh: expose a visible refresh alternative and prevent conflicts with page scrolling.
- Animated gradient border: avoid low-contrast motion and excessive GPU usage.
- Route transition: preserve scroll and focus behavior where expected.
- Morphing navigation icon: preserve a stable accessible name.
- Confetti: reserve for genuinely meaningful success and respect reduced motion.
- Scroll progress: use only when progress helps users orient themselves.
- Circular reveal: provide a simple fallback transition.
- Gesture bottom sheet: support drag, buttons, escape, focus trapping when modal, and appropriate dismissal thresholds.

## Implementation rules

- Prefer CSS transitions/animations for simple state changes; use a motion library when orchestration, shared layout, gesture physics, or interruption handling justifies it.
- Animate transform and opacity where possible; avoid repeatedly animating layout properties on large trees.
- Avoid timers that drift from actual asynchronous state.
- Keep animation state separate from business state.
- Ensure an interrupted animation resolves to a valid final UI state.
- Avoid simultaneous animations that compete for the same element.
- Test animation at 60Hz and under throttled conditions where practical.
