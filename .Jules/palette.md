## 2024-05-18 - Icon-Only Button Accessibility Pattern
**Learning:** Found multiple instances of icon-only buttons (`<button>`) missing `aria-label` attributes across several components (e.g., `ChatInterface.tsx`, `BookingPanel.tsx`, `ItineraryPanel.tsx`, `NearbyPlaces.tsx`). While some have `title` attributes, `aria-label` provides a stronger accessibility standard for screen readers when visible text is absent.
**Action:** Always verify icon-only buttons include `aria-label` and add them as a standard UX enhancement for the design system.
