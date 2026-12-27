# Navigation, Gestures, and Responsive Design

## Navigation foundations

- Navigation must reflect the information architecture and the user's most common tasks.
- Use a clear active state, readable labels, consistent icons, and predictable back behavior.
- Preserve context when switching sections when the product requires it.
- Support deep links, browser history, and refresh behavior for web applications.
- Never make a gesture the only way to access a critical action.
- Do not create multiple competing navigation systems without a clear reason.
- Use platform conventions where they reduce learning cost.

## Navigation pattern catalog

1. **Collapsing bottom navigation:** It may compact during scroll to reclaim space. Do not hide essential destinations or make the bar's state unpredictable. Provide a way to restore the full bar.
2. **Floating pill navigation:** A detached pill can make a mobile navigation bar feel lightweight. Keep safe-area spacing, sufficient hit areas, contrast, and scroll/content clearance.
3. **Expandable bottom menu:** A bottom bar may expand into a create/action menu. Communicate the expanded state, close affordance, focus order, and Escape behavior.
4. **Swipe between tabs:** Horizontal gestures may switch adjacent sections. Do not intercept gestures that belong to carousels, sliders, maps, text selection, or browser navigation. Provide visible tab controls.
5. **Animated icons:** Animate selected icons only when it reinforces state. Keep icon labels and accessible names stable.
6. **Bottom search:** Place search near the thumb when it improves one-handed use. Ensure keyboard appearance does not cover results or controls; support clear, submit, and dismiss.
7. **Push-over drawer:** A side drawer may shift content instead of overlaying it. Use only when the spatial relationship helps orientation; ensure content does not become unreachable and focus remains managed.
8. **Long-press shortcuts:** Provide visible discoverability and an equivalent menu/button/keyboard route. Do not rely on undocumented long-press behavior.
9. **Collapsing title:** Shrink a large title into a compact sticky header while preserving the page identity and reading context.
10. **Swipe back anywhere:** Use cautiously. Broad gestures can conflict with controls and platform navigation. Prefer standard edge gestures where the platform owns them, and never intercept browser/system navigation without a clear, tested reason.

## Additional navigation patterns

- Command palette: use Cmd/Ctrl+K when keyboard-driven workflows are valuable; include search, grouped commands, recent actions where appropriate, and full keyboard support.
- Shortcut hints: show shortcuts alongside actions but do not make shortcuts mandatory.
- Contextual menus: open near the trigger, remain within the viewport, and support keyboard navigation.
- Safe-triangle mega-menu behavior: use pointer intent and a triangular safe region to avoid switching menu columns while the pointer moves diagonally. Add delays only where they reduce accidental switching; touch and keyboard users need equivalent navigation.
- Breadcrumbs: use for deep hierarchical navigation, not shallow pages.
- Master-detail / split view: use when users need to compare a list and selected item. Adapt to a stacked view on narrow screens.
- Bottom sheets: define modal vs non-modal behavior, snap points, drag threshold, focus behavior, and dismissal.
- Predictive back: preview prior context only where the platform/browser supports it and the interaction does not conflict with native navigation.

## Responsive and adaptive design

- Design from content and tasks, not from a fixed device list.
- Use mobile-first as a planning approach when mobile constraints are important; it is not a mandate to make desktop an enlarged phone screen.
- Choose breakpoints where content or layout stops working, not solely by device brand.
- Use fluid sizing and container queries where supported and beneficial.
- Use CSS Grid and Flexbox for responsive composition; avoid hardcoded viewport coordinates for core layout.
- Test dynamic viewport units, keyboard resize, safe-area insets, orientation changes, zoom, and long content.
- Keep readable line length and appropriate content density on wide screens.
- Reflow information on narrow screens; do not simply scale desktop tables and sidebars down.
- Use horizontal scrolling only when content genuinely benefits from it and affordance is clear.
- Ensure fixed and sticky elements do not cover content, focus targets, anchors, or the on-screen keyboard.
- Preserve functionality under browser zoom and text enlargement.
- Test at least one narrow, one medium, and one wide viewport, plus an unusually long label/content case.

## Safe area and thumb reach

- Use environment safe-area insets for notches, rounded corners, and home indicators when supported.
- Avoid placing critical controls at hard-to-reach edges on mobile.
- Use touch target sizes that meet accessibility guidance; do not trade target size for visual compactness.
- Keep scrollable content above fixed bottom navigation and provide enough bottom padding.

## Gesture conflict checklist

Before implementing a gesture, identify:
- What starts the gesture?
- What cancels it?
- What other components may claim the same direction?
- Is there a non-gesture alternative?
- Does it work with keyboard and assistive technology?
- Does it preserve browser and OS expectations?
