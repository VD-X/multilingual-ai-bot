## 2026-07-07 - Icon-only Buttons Missing Accessible Attributes
**Learning:** Icon-only destructive buttons (like trash icons) across multiple panels lacked explicit ARIA labels, creating accessibility gaps for screen readers.
**Action:** Ensure all icon-only interactive elements receive both an `aria-label` for screen readers and a visual `title` tooltip for sighted users.
