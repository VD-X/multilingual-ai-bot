## 2025-01-20 - Missing ARIA labels and focus states on icon-only buttons
**Learning:** The application's design system frequently uses circular icon-only buttons (styled with `rounded-full` and `lucide-react` icons), which require explicit `aria-label` attributes for screen reader accessibility and `focus-visible:ring-2` for keyboard navigation.
**Action:** Always verify icon-only buttons have `aria-label`, `title` for visual tooltip, and explicit `focus-visible:ring-2` along with `outline-none` to override default browser focus rings.
