## 2025-05-18 - Stage drawer close button accessibility
**Learning:** Interactive controls in custom drawer interfaces should use native `<button>` elements with `type="button"`, `aria-label`, and `:focus-visible` styles rather than clickable `<span>`s to ensure keyboard navigation and screen reader accessibility.
**Action:** Always wrap interactive overlay actions in semantic `<button>` elements with ARIA attributes and focus-visible outlines.
