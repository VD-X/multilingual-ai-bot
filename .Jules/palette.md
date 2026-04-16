## 2024-05-15 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Icon-only interactive elements in complex components (like chat interfaces and mapping panels) frequently lack ARIA labels, creating accessibility barriers for screen reader users.
**Action:** When adding new icon-only buttons (like map toggles, media controls, or chat actions), always explicitly require an `aria-label` attribute in the code review guidelines for this application.
