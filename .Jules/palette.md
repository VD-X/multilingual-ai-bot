## 2024-05-24 - Icon-Only Button Accessibility in Overlays
**Learning:** The app makes heavy use of icon-only buttons in overlay UI elements (like image lightboxes and map toggles) which completely lack screen reader context.
**Action:** Always verify `aria-label` or `title` attributes on icon-only buttons, especially those placed absolutely over content like maps or images.