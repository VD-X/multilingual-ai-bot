## 2024-05-18 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Found multiple icon-only buttons across components (`ChatInterface`, `BookingPanel`, `ItineraryPanel`, `MapComponent`) missing `aria-label`s, creating an accessibility gap for screen readers.
**Action:** Always add descriptive `aria-label`s to icon-only buttons (`Trash2`, `Mic`, `Send`, `ChevronLeft`/`Right`, etc.) to improve keyboard/screen reader accessibility.
