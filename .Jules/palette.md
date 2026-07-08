## 2026-07-08 - Accessible Icon-Only Buttons
**Learning:** The application's design system frequently uses circular icon-only buttons (styled with `rounded-full` and `lucide-react` icons), which require explicit `aria-label` attributes for screen reader accessibility, as well as distinct keyboard focus states (`focus-visible:ring-2 outline-none`).
**Action:** When adding new icon-only controls, always include `aria-label`, `title`, and explicit keyboard focus indicators.
