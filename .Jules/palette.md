## 2024-05-15 - ARIA Labels for Icon-Only Buttons
**Learning:** Found several icon-only buttons across `ChatInterface`, `BookingPanel`, and `ItineraryPanel` that lack `aria-label` attributes. Screen reader users would only hear "button" for these controls.
**Action:** Always verify that icon-only buttons have descriptive `aria-label` attributes for accessibility.
