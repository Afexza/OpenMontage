# Palette's Journal - UX & Accessibility Learnings

## 2025-05-18 - Interactive Custom Elements in Vanilla JS Web Apps
**Learning:** Custom interactive elements like `.stage` cards in vanilla JS dynamic rails need explicit `role="button"`, `tabindex="0"`, `aria-expanded`, and keyboard handlers (`Enter` and `Space`) alongside visual `:focus-visible` styles to be accessible for screen reader and keyboard users.
**Action:** When making custom non-button DOM nodes interactive in `backlot/ui`, always attach proper ARIA attributes, keyboard event listeners, and `:focus-visible` CSS rules.
