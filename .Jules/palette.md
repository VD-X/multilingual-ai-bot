## 2025-04-06 - Missing ARIA Labels on Primary Interactions
**Learning:** Found a recurring pattern in the chat interface where critical primary action buttons (like Send Message, Start/Stop Recording, and image interactions) only had icons and sometimes a `title` attribute, but lacked explicit `aria-label`s. Screen readers might fail to announce the button's purpose without it.
**Action:** Always verify that every icon-only button, especially those driving core user flows like messaging and voice input, has a descriptive `aria-label` to ensure full accessibility for all users.
