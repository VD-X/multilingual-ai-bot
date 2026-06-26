## 2024-06-26 - Missing Aria Labels on Icon Buttons
**Learning:** The design system frequently uses circular icon-only buttons (like Trash2 or Mic) for clear actions, but these lack explicit `aria-label` attributes making them inaccessible to screen readers.
**Action:** Adding `aria-label` alongside the `title` attribute to all icon-only buttons.
