# Code Quality Report

This wiki collects common coding mistakes and improvements found in our projects. The goal is to improve code quality and maintainability by documenting patterns, pitfalls, and better practices.

---

[route fixes, deckvisibility to enum](https://github.com/Noava-Dev/noava/commit/aa49aeb7b4e56c7cdeb7ff9daacbffad25b24687#diff-9bb91ba3d49776b4c66cc01e92e5b41039fd22c7089a88a8dc2877a4b3cfb09e)
- Keep AppRoutes structured and documented for quick extensibility
- Using Enums instead `as const` objects (DeckVisibility, InvitationStatus)
- Using normal imports instead of type imports (`import { type Deck }`)
- Remove all console logs as soon as you are done with them