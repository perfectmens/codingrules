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

### Start with a restrained palette

Use the 60–30–10 principle as a visual-balance heuristic, not a rigid pixel or area calculation:

- **About 60% — background:** the quiet base that lets content breathe. Prefer neutral, low-chroma backgrounds such as `#FFFFFF` or `#FAFAFA` in light themes and `#121212` or `#0F0F10` in dark themes. Avoid saturated page-wide backgrounds unless the product concept clearly requires them.
- **About 30% — surfaces:** cards, navigation, inputs, grouped sections, and other layers. Derive these from the background family with a subtle lightness shift rather than introducing unrelated hues by default. For example, a light theme might use background `#FFFFFF`, surface `#F5F5F5`, and border `#E5E5E5`; a dark theme might use background `#121212`, surface `#1E1E1E`, and border `#2A2A2A`.
- **About 10% — action and emphasis:** reserve the strongest brand color for the most important interactive or selected elements, such as the primary action, active navigation, and key links. It should guide attention rather than decorate every component.

The proportions describe perceived visual weight, not a requirement that exactly 60%, 30%, and 10% of screen pixels use those colors. Content, imagery, charts, status indicators, and platform conventions may justify exceptions.

### Build semantic tokens

- Start with a small set of theme tokens for background, surface, text, muted text, border, and brand/action. Add tokens when a real interface need appears; do not force every element into one of five colors.
- Keep semantic status colors—success, warning, danger, and informational—distinct from the brand/action color. Use them only when the status is meaningful and pair color with text, icons, or other non-color cues.
- Define tokens by role rather than hard-coding hex values throughout components. Components should consume semantic tokens so themes can evolve consistently.
- Use a coherent neutral family for backgrounds and surfaces. A subtle tint may be appropriate for a brand or product context, but avoid mixing unrelated hues without a clear system.
- In dark themes, do not simply invert light-theme colors. Tune surface steps, text contrast, borders, overlays, and elevation for dark backgrounds.
- Verify text, controls, focus indicators, disabled states, and meaningful graphical objects against applicable contrast requirements in every theme.

### Control emphasis

- Give each screen a clear primary action. Secondary actions should be visually quieter; destructive actions should use an appropriate semantic treatment.
- Do not apply the brand color to every heading, icon, badge, chart, border, and decorative element. Repeated emphasis weakens hierarchy.
- Use neutral treatments for most icons and headings unless color conveys a real state or category.
- In charts and data visualizations, use a deliberate categorical or sequential palette where multiple series need to be distinguished; do not force all data into the single action color.
- Avoid relying on color alone to communicate clickability, selection, status, or importance.

### The squint test

- Inspect the interface zoomed out (for example, around 25%) or briefly squint at it.
- Ask what attracts attention first. Ideally, the primary action or the screen's most important content should lead.
- If several unrelated elements compete, reduce the number or intensity of accent treatments.
- If nothing stands out, strengthen the primary action's hierarchy using contrast, size, placement, or spacing—not color saturation alone.
- Repeat the check in light and dark themes and at realistic mobile and desktop sizes.

### Effects and depth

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
