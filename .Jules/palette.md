## 2025-05-15 - Interactive Audio Waveform Accessibility Pattern
**Learning:** Interactive `<div class="wave">` elements in Backlot filmstrip cards were icon/visual-only buttons lacking ARIA labels, semantic role, tabindex, keyboard events, and focus indicators.
**Action:** When making custom interactive controls accessible, always add `role="button"`, `tabindex="0"`, a descriptive `aria-label`, `Enter`/`Space` keydown handlers, and explicit `:focus-visible` styling.
