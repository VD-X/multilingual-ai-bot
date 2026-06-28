## 2024-06-28 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Icon-only buttons (like the send message and map toggles in ChatInterface.tsx) frequently lack `aria-label` attributes, relying solely on visual icons. This makes them inaccessible to screen readers.
**Action:** Consistently add `aria-label` along with `title` to all icon-only buttons for full accessibility support while preserving the visual tooltip, and include keyboard focus indicators (`focus-visible:ring-2`).
