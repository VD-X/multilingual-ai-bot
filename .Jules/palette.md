## 2024-05-24 - Missing ARIA Labels on Icon-Only Buttons
**Learning:** Found multiple instances where icon-only buttons (like Send and Trash icons) lacked ARIA labels, making them inaccessible to screen readers. This is a common accessibility issue pattern specific to this app's components.
**Action:** Ensure all newly added icon-only buttons include an `aria-label` or `title` attribute for screen reader accessibility.
