## 2024-05-14 - Missing ARIA labels on Icon-only buttons
**Learning:** Found multiple instances where circular icon-only buttons in the application (`ChatInterface.tsx`, `ItineraryPanel.tsx`) are missing `aria-label` attributes. Screen readers rely on these attributes since the visible "label" is purely graphical (an SVG icon from `lucide-react`).
**Action:** When adding or updating icon-only buttons (especially those styled with `rounded-full` or lacking explicit inner text), ensure an appropriate and descriptive `aria-label` is applied to improve accessibility.
