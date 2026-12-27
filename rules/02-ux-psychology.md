# UX Psychology and Behavioral Design

Use behavioral principles to reduce friction and improve comprehension—not to manipulate users. These are design heuristics, not universal laws. Validate important decisions with user research and product data.

## 1. Decision making

- **Hick's Law:** More equally plausible choices can increase decision time. Reduce irrelevant choices, group options, and make the common path clear. Do not remove necessary choice or hide meaningful alternatives.
- **Choice Overload / Paradox of Choice:** Too many options can discourage decisions in some contexts. Curate, categorize, and provide comparison tools; the “24 jams vs 6 jams” example is illustrative, not a universal conversion benchmark.
- **Cognitive Load:** Working memory is limited. Remove redundant information, use clear labels, and separate complex tasks into understandable steps.
- **Progressive Disclosure:** Present the essentials first and reveal advanced controls when needed. Keep costs, risks, permissions, and irreversible consequences visible.
- **Chunking:** Group related information into meaningful sections. Do not split a naturally connected workflow just to create more steps.
- **Occam's Razor:** When alternatives satisfy the same need, prefer the simpler and more understandable design.
- **Pareto Principle:** Prioritize frequent and high-value workflows, but use actual usage evidence instead of assuming a fixed 80/20 distribution.
- **Default Effect:** Choose safe, user-beneficial defaults. Explain consequential defaults and never preselect paid, risky, public, or privacy-invasive options deceptively.

## 2. Attention

- **Von Restorff Effect:** A distinctive item attracts attention. Reserve emphasis for the most important action; too many highlighted elements cancel each other out.
- **Visual Hierarchy:** Use size, position, weight, contrast, and spacing to establish reading order. Do not rely on color alone.
- **Serial Position Effect:** Users may remember first and last items more readily. Place high-priority content deliberately and keep long lists scannable; do not assume this effect applies equally to every task.
- **Banner Blindness:** Users may ignore content that looks like advertising. Make important product information look integrated and clear, never disguise ads or deceptive promotions as controls.
- **Fitts's Law:** Larger and closer targets are easier to acquire. Make primary actions easy to reach and provide generous hit areas, especially on touch devices.
- **Figure-Ground:** Separate foreground content from background using contrast, layering, and focus. Overlays must preserve context and readable contrast.
- **Closure:** People perceive incomplete shapes as whole. Partial cards or clipped previews may suggest more content, but always provide clear affordances and accessible alternatives.
- **Cognitive Tunneling:** Under stress or focused attention, people may miss peripheral information. Put critical warnings and next actions close to the task.
- **Attentional Blink:** Rapid sequential alerts can be missed. Avoid stacking urgent prompts; allow time to perceive and respond, and provide persistent status for important events.

## 3. Memory and expectation

- **Miller's Law:** Group information into manageable chunks. “Seven plus or minus two” is not a strict UI limit; actual capacity varies by material and expertise.
- **Recognition Over Recall:** Show choices, labels, examples, recent items, and visible state rather than requiring memorization.
- **Jakob's Law:** Familiar conventions reduce learning cost. Use platform-standard behaviors unless a justified product need supports a departure.
- **Mental Models:** Match the interface to how users believe the system works. Explain necessary differences.
- **Consistency Principle:** Reuse labels, icons, spacing, and behaviors across the product. Consistency should not preserve a known usability defect.
- **Predictive Processing:** Unexpected layout shifts and inconsistent behavior can feel broken. Preserve stable structure and communicate state changes.
- **Schema Incongruence:** A control placed in an unexpected category can confuse users. Group features where users naturally expect to find them.
- **Metacognition:** Help users judge whether they understand a task. Provide previews, summaries, validation, and confirmation before consequential actions.

## 4. Gestalt grouping

- **Proximity:** Place related elements near each other and separate unrelated groups.
- **Common Region:** Use cards, panels, or background regions to show shared context. Avoid boxes around every element.
- **Similarity:** Reuse appearance for controls with the same role. Different-looking controls should communicate meaningful differences.
- **Uniform Connectedness / Connectedness:** Lines, shared surfaces, and connectors can communicate relationships and sequence. Do not rely on connectors alone for meaning.
- **Prägnanz:** Prefer simple, stable visual structures over unnecessarily complex compositions.

## 5. Motivation and task completion

- **Goal Gradient:** Visible progress can motivate completion. Use accurate progress indicators and never exaggerate progress.
- **Zeigarnik Effect:** Incomplete tasks can remain salient. Show unfinished work when it helps users resume; avoid guilt-inducing reminders.
- **Endowed Progress:** A legitimate head start can help users begin. Never fake completed steps or misrepresent user progress.
- **Reward Feedback:** Small success feedback can make actions understandable and satisfying. Use celebration proportionately; do not exploit compulsive reward loops.
- **Peak-End Rule:** Important moments and the ending can strongly shape overall impression. Make critical milestones and completion clear and respectful.
- **Parkinson's Law:** Open-ended tasks can expand. Reduce unnecessary steps, autofill known data with permission, and provide useful scope boundaries; do not create artificial urgency.

## 6. Trust and persuasion

- **Social Proof:** Reviews and adoption signals can help users assess trust. Use genuine, current, representative evidence and disclose incentives.
- **Loss Aversion:** Users may be sensitive to loss. Explain real consequences neutrally; never manufacture fear or conceal alternatives.
- **Commitment and Consistency:** Small commitments can support progress. Do not use them to trap users in unwanted purchases or subscriptions.
- **Reciprocity:** Give useful value before asking for engagement. Do not imply users owe data, payment, or consent in return for basic functionality.
- **Scarcity:** State limited availability only when it is real and verifiable. No fake countdowns, fake stock, or fabricated urgency.
- **Cognitive Dissonance:** After consequential decisions, clear receipts, explanations, cancellation paths, and reassurance can reduce uncertainty. Never use reassurance to conceal a bad outcome.

## 7. Effort and system support

- **Tesler's Law:** Some complexity is inherent. The system should handle complexity where possible, but preserve user control and explain important trade-offs.
- **Cognitive Offloading:** Let the interface remember useful context—saved preferences, drafts, autofill, and recent items—with privacy controls and clear consent.
- **Aesthetic-Usability Effect:** Polished visuals may influence perceived usability. Aesthetic quality never excuses poor accessibility or actual usability.
- **Paradox of the Active User:** People often start using software without reading instructions. Make core behavior discoverable, provide contextual help, and support undo.

## 8. Advanced concepts

- **Distributed Cognition:** Work may be shared across people and tools. Support shared artifacts, comments, history, clear ownership, and collaboration context.
- **Embodied Cognition:** Physical metaphors and gestures can make actions intuitive (for example, dragging an item to reorder). Ensure gestures remain discoverable, accessible, and reversible when appropriate.

## Ethical application checklist

Before using a persuasion or behavioral pattern, ask:
- Is the behavior truthful?
- Does it preserve informed choice?
- Can users decline or reverse it?
- Does it protect privacy and vulnerable users?
- Would the same design still seem fair if explained plainly?

If not, do not use it.
