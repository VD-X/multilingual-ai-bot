## 2025-02-12 - Icon-Only Button Accessibility Pattern
**Learning:** In the project's ChatInterface and BookingPanel components, many icon-only buttons (like settings, photo/map toggles, and image gallery navigation) rely entirely on visual context and `title` attributes without screen-reader accessible names (e.g. `aria-label`).
**Action:** Adding explicit `aria-label` attributes alongside `title` attributes to all icon-only buttons provides critical accessibility context for screen readers without impacting visual layout.
