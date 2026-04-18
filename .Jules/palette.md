## 2024-05-24 - Prevent Accidental Data Loss on Global Reset
**Learning:** The "Clear Chat" button performs a global reset of all trip-related persistence (chat, itinerary, bookings) but lacked a confirmation dialog, making accidental data loss highly likely given its proximity to the language picker.
**Action:** Always enforce a confirmation step (e.g., `window.confirm` or a modal) for destructive actions that have cascading effects across multiple system components.
