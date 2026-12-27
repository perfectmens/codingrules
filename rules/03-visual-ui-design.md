# Visual UI Design Rules

## Objective

Create clear, coherent, distinctive interfaces with a strong visual hierarchy. Visual polish must serve comprehension and task completion.

## Layout and spacing

- Use a consistent spacing system. An 8-point base grid is a useful default: 4px for fine adjustments where necessary, then 8, 16, 24, 32, 40, 48, 64, and larger increments.
- Apply the grid consistently; do not force every measurement to a multiple of eight when typography, borders, or platform constraints require a different value.
- Establish alignment lines and consistent page gutters.
- Use whitespace to separate concepts and create hierarchy, not merely to fill space.
- Choose layout density based on task frequency, content volume, screen size, and user expertise.
- Use grids, flex layouts, and constraints rather than arbitrary absolute positioning for ordinary responsive UI.
- Avoid placing too many unrelated cards, borders, or nested panels on one screen.

## Visual hierarchy

- Give each screen one primary purpose and a clear focal point.
- Use size, weight, position, contrast, and spacing to establish reading order.
- Make primary, secondary, and destructive actions visually distinct.
- Do not make every heading, card, badge, or button visually dominant.
- Do not rely on color alone to signal state or importance.
- Maintain sufficient contrast for text, controls, and focus indicators.

## Affordance and signifiers

- Make interactive elements look and behave interactively. Buttons, links, fields, sliders, and draggable elements need visible cues.
- Do not make static decoration look like a control.
- Use labels, icons, focus states, hover states, cursor changes, and placement as supporting signifiers; never rely on hover or cursor alone.
- Make disabled, selected, expanded, pressed, and destructive states distinguishable.
- For unfamiliar interactions, show a concise hint or visible affordance rather than expecting users to discover a hidden gesture.

## Typography

- Define a type scale with named roles: display, page title, section title, body, label, caption, and code.
- Use a limited, intentional set of font families and weights.
- Use fluid typography only when it improves scaling; clamp sizes to prevent unusable extremes.
- Keep body text readable with appropriate line length, line height, and contrast.
- Use balanced headline wrapping when it improves composition, but never insert awkward manual line breaks on small screens.
- Use tabular numerals for aligned measurements, prices, counters, and financial tables.
- Use optical alignment where mathematical alignment looks visually incorrect; check icons, baselines, and punctuation by eye.
- Do not use font size alone to communicate semantic heading structure.

## Color and surface

- Define semantic color roles: background, surface, elevated surface, text, muted text, border, primary, secondary, success, warning, danger, and focus.
- Use color consistently and verify contrast in light and dark themes.
- Use gradients, gradient mesh, ambient light, and radial glows sparingly to support depth or brand identity.
- Use soft shadows to communicate elevation, not as decoration on every element.
- Layered glass or glassmorphism is appropriate only when the background remains sufficiently quiet and text contrast remains accessible. Provide a solid-surface fallback.
- Neumorphism can reduce perceived affordance and contrast; use cautiously and never for critical controls without clear boundaries.
- Avoid noisy backgrounds behind text and controls.
- Do not use color combinations that communicate meaning only to users with typical color vision.

## Composition patterns

- **Full-bleed hero:** Use edge-to-edge imagery or color when it supports the story and works across crops. Keep text readable and provide responsive focal-point handling.
- **Bento grid:** Use varied tile sizes to show related content hierarchy. Do not use tile variation when a simple list or table is clearer.
- **Z-pattern / F-pattern:** Treat these as possible scanning tendencies, not rigid templates. Real reading behavior depends on content, language, device, and task.
- **Figure-ground:** Maintain strong separation between foreground controls and background.
- **Closure / partial preview:** A clipped card may hint at horizontal scrolling, but provide visible affordance and keyboard/touch alternatives.

## Imagery and icons

- Use images that communicate the product, content, or task; avoid generic decoration that competes with important information.
- Preserve correct image aspect ratios and provide responsive crops and meaningful alt text.
- Use consistent icon families, stroke weights, and optical sizing.
- Pair unfamiliar icons with visible labels.
- Decorative imagery should be hidden from assistive technology where appropriate.
- Do not use emoji as a substitute for a consistent production icon system unless that is an intentional product choice.

## Corners and depth

- Use a coherent radius scale for controls, cards, sheets, and dialogs.
- Continuous or squircle-like corners may be used when supported by the design language; do not claim CSS border-radius is mathematically identical to a platform's continuous corner geometry.
- Maintain clear visual boundaries between adjacent surfaces.
- Elevation should reflect interaction and layering, not create fake depth that obscures hierarchy.

## Responsive visual checks

- Check small, medium, and large viewports.
- Verify content does not overflow, clip, overlap, or become excessively wide.
- Check long labels, translated text, large text settings, and zoom.
- Keep critical actions visible and reachable.
- Ensure imagery, type, and grid composition adapt rather than simply shrink.

## Anti-patterns

- Do not add glass, glow, gradients, parallax, blur, or animation just because they are fashionable.
- Do not copy a visual reference so literally that the result loses product context or accessibility.
- Do not put important content inside low-contrast translucent surfaces.
- Do not reduce font sizes to fit a dense layout; reorganize the content first.
- Do not use a hero section that pushes the primary task too far below the fold without a clear reason.
- Do not add decorative labels or badges that do not communicate useful information.
