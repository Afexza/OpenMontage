## 2025-05-18 - Keyboard Navigation & ARIA Semantics on Custom Stage Rail
**Learning:** Custom interactive elements (like `<div>` stage nodes in the rail) lack native keyboard focus, screen-reader semantics (`role="button"`), state communication (`aria-expanded`), and keydown handling by default. Without these, keyboard and screen-reader users cannot discover or toggle drawers.
**Action:** Always add `role="button"`, `tabindex="0"`, `aria-expanded`, descriptive `aria-label`, keydown handler (`Enter`/`Space`), and `:focus-visible` styling when making custom container elements interactive.
