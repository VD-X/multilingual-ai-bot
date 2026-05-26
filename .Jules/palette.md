## 2024-05-26 - Added ARIA labels to icon-only buttons
**Learning:** Found multiple icon-only buttons in ChatInterface.tsx lacking `aria-label` attributes (e.g., clear chat, voice transcription, send message, map toggle, previous/next image, close modal). These missing labels severely impact screen reader usability, as the underlying `lucide-react` icons don't convey descriptive text.
**Action:** Consistently add descriptive `aria-label` attributes to all interactive elements that only contain icons without visible text labels.
