## 2025-05-20 - Stage Navigation Accessibility in Backlot Board
**Learning:** Custom interactive pipeline stages implemented as `<div>` elements with `onclick` handlers prevent keyboard users from accessing or expanding stage details. Adding semantic `<button>` elements with `aria-label` and `aria-expanded` attributes restores native keyboard navigation (Tab/Space/Enter) and screen reader support without breaking CSS layout.
**Action:** Always prefer native `<button>` elements over `<div>` or `<span>` for click handlers in dynamic UI rails and interactive cards.
