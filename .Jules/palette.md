## 2025-08-27 - Semantic Controls for Custom Board UI
**Learning:** Custom controls in single-page dashboard apps rendered with `<span>` tags lack essential keyboard navigation, focus visible rings, and screen reader labels.
**Action:** Always render interactive triggers using semantic `<button type="button">`, apply explicit `aria-label` attributes to icon-only controls, and style `:focus-visible` indicators.
