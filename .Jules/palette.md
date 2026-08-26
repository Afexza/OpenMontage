## 2025-05-18 - Stage Drawer Close Button Accessibility
**Learning:** Interactive controls in HTML custom component templates (like stage drawers) are often rendered using passive `span` or `div` elements with click handlers, preventing keyboard navigation (Tab / Space / Enter) and missing ARIA context.
**Action:** Always use semantic `<button type="button">` with descriptive `aria-label` and visible `:focus-visible` styles for action controls.
