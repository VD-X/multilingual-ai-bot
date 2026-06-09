## 2026-06-09 - Adding ARIA labels to icon-only buttons
**Learning:** Found several icon-only buttons in the application (like image gallery navigation, send buttons, booking remove buttons) missing explicit 'aria-label' and 'title' attributes. While they are visually identifiable by icons, screen reader users would not be able to understand their purpose without clear text alternatives.
**Action:** Always add 'aria-label' for screen readers and 'title' for native visual tooltips to buttons containing only icons, especially inside interactive components like galleries and chat interfaces.
