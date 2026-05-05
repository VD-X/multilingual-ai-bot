## 2024-03-24 - Missing ARIA Labels on Icon-only Buttons
**Learning:** Found multiple icon-only buttons in `ChatInterface.tsx` missing `aria-label` attributes (e.g., Send, Mic/MicOff, Map/ImageIcon toggle, gallery navigation). This makes these interactive elements inaccessible to screen reader users as they only contain SVG icons without any accessible text.
**Action:** When adding icon-only buttons to the UI, ensure they always have a descriptive `aria-label` attribute that clearly communicates the button's action. This is crucial for accessibility.
