## 2024-05-18 - Missing ARIA Labels on Icon Buttons
**Learning:** Found several icon-only buttons (like Send, Mic, Clear Chat) in ChatInterface.tsx that are missing accessibility labels, which hurts screen reader users. The app lacks `aria-label` attributes on button components.
**Action:** Always verify icon-only buttons have descriptive `aria-label` attributes for proper accessibility.
