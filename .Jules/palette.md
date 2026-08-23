## 2025-08-23 - Stage Rail Accessibility Patterns in Vanilla JS
**Learning:** In custom vanilla JS UI frameworks using `el()` helpers, interactive `<div>` elements used as buttons/toggles (like stage rail nodes and close icons) miss keyboard navigation (Enter/Space), ARIA roles, and `:focus-visible` styles by default.
**Action:** When creating custom interactive elements in Backlot, add `role="button"`, `tabindex="0"`, `aria-label`, `aria-expanded` (if toggle), `onkeydown` (handling Enter and Space with `e.preventDefault()`), and `:focus-visible` outline styles in CSS.
