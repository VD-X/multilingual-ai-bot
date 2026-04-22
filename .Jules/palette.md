## 2024-06-03 - Missing ARIA Labels on Icon-Only Buttons
**Learning:** Found several icon-only buttons (like gallery navigation, mic toggle, send button) in `ChatInterface.tsx` that lacked `aria-label`s, making them inaccessible to screen readers.
**Action:** Always verify that buttons containing only icons (Lucide icons, SVGs, etc.) have descriptive `aria-label` or `title` attributes that explain their function.
