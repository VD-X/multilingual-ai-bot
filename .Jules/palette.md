## 2023-11-20 - Icon-only buttons need ARIA labels
**Learning:** React framer-motion components and general icon-only buttons (`<button><Icon /></button>`) don't naturally communicate their purpose to screen readers. This application frequently uses a clean design language with icon buttons instead of text.
**Action:** Always add descriptive `aria-label` or `title` tags combined with `aria-label` directly on the button element to ensure screen reader users have equal context as visual users.
