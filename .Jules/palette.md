## 2024-05-18 - Missing ARIA labels on common ChatInterface and BookingPanel buttons
**Learning:** Found several recurring icon-only buttons lacking `aria-label`s, which is a known pattern across this app's components, especially in high-traffic files like ChatInterface.tsx and BookingPanel.tsx.
**Action:** Always verify custom icon-only buttons (like those mapped to toggle map/image views or delete actions) have appropriate ARIA labels for screen reader support.
