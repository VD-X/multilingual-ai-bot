## 2025-03-01 - Icon-Only Button Accessibility
**Learning:** Found multiple instances of icon-only buttons in the ChatInterface component lacking `aria-label` attributes, which makes them inaccessible to screen readers.
**Action:** Adding `aria-label` attributes to icon-only buttons is a crucial accessibility requirement. Will always ensure icon-only buttons have descriptive `aria-label` attributes and native visual `title` tooltips for sighted users.
