## 2024-11-20 - Add Missing ARIA Labels to Icon-Only Buttons
**Learning:** Icon-only buttons (using Lucide icons) in image carousels, maps toggles, chat interfaces etc., without visible text need `aria-label`s for screen reader accessibility, otherwise they appear as empty buttons.
**Action:** Always add descriptive `aria-label`s to `button` elements that only contain icons.
