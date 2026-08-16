## 2025-05-18 - Stage Rail Keyboard Navigation in Backlot UI
**Learning:** In custom dashboard interfaces built with lightweight DOM utilities, custom interactive elements (like pipeline stage nodes) often lack default focusability and screen reader semantics unless explicitly given `role="button"`, `tabindex="0"`, `aria-expanded`, and keydown handlers for Enter/Space.
**Action:** Always complement `onclick` on non-button `<div>` elements with `role="button"`, `tabindex="0"`, `aria-label`, `aria-expanded`, and an `onkeydown` handler for Enter/Space, alongside CSS `:focus-visible` styles.
