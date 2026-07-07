## 2024-11-20 - Accessible Icon-Only Buttons
**Learning:** Icon-only buttons (like Mic, Send, Lightbox Close) in the chat interface are missing screen reader labels and keyboard focus indicators, making them invisible to visually impaired users and hard to navigate via keyboard. Providing a dynamic `title` on disabled buttons also improves UX for sighted users.
**Action:** Always pair `aria-label` with `title` for icon-only buttons, add `focus-visible:ring-2 focus-visible:ring-[color] outline-none` for keyboard navigation, and provide helpful disabled tooltips.
