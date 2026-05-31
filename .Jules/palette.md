## 2026-05-31 - Add ARIA Labels to Icon-Only Buttons
**Learning:** Found several icon-only buttons missing ARIA labels, making them inaccessible to screen readers. This is a common pattern in chat interfaces and booking panels (e.g. toggle views, gallery navigation, voice recording, send message, remove booking).
**Action:** Adding meaningful `aria-label` attributes to all icon-only buttons to ensure actions are described correctly to assistive technologies.
