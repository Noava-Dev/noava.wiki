# Code Quality Report

This wiki collects common coding mistakes and improvements found in our projects. The goal is to improve code quality and maintainability by documenting patterns, pitfalls, and better practices.

---

- Keep AppRoutes structured and documented for quick extensibility
- Using Enums instead `as const` objects (DeckVisibility, InvitationStatus)
- Using normal imports instead of type imports (`import { type Deck }`)
- Remove all console logs as soon as you are done with them