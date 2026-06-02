## 2026-06-02 - Accessibility: ARIA labels on icon-only buttons
**Learning:** React applications frequently use icon-only buttons for concise UI, which are completely invisible to screen readers without explicit `aria-label` attributes. Even when visual tooltips like `title` exist, screen readers may handle them inconsistently compared to `aria-label`.
**Action:** Always add an explicit `aria-label` alongside the `title` attribute to icon-only buttons to guarantee accessibility for visually impaired users.
