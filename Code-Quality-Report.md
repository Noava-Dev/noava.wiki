# Code Quality Report

This wiki collects common coding mistakes and improvements found in our projects. The goal is to improve code quality and maintainability by documenting patterns, pitfalls, and better practices.

---

[route fixes, deckvisibility to enum](https://github.com/Noava-Dev/noava/commit/aa49aeb7b4e56c7cdeb7ff9daacbffad25b24687#diff-9bb91ba3d49776b4c66cc01e92e5b41039fd22c7089a88a8dc2877a4b3cfb09e)
- Keep AppRoutes structured and documented for quick extensibility
- Using Enums instead of `as const` objects (DeckVisibility, InvitationStatus)
- Using normal imports instead of type imports (`import { type Deck }`)
- Remove all console logs as soon as you are done with them

[colors, design streamlining home, faq, settings](https://github.com/Noava-Dev/noava/commit/1e1ef0235bc77686a669a26a29710fb399794f24)
- Use colors defined in tailwind.config.js
- Add colors if necessary but discuss first
- Use other pages as an example for styling
- Avoid tailwind default colors where possible
- Always look if the component you're making already exists
- Prevent unnecessary div nesting and experiment to understand the structure of your (imported) components
- Add your components to logical subfolders if necessary (Example: NoavaFooter moved to /shared/components/navigation)

[Restructure backend to route-based](https://github.com/Noava-Dev/noava/commit/7236e30dad439b8947fcad0b1ac1ba7b0c9748f4)
- Use <Skeleton /> component for loading state (Made by Brent, I just moved it to a component)
- Updated folder structure to follow our agreed route-based architecture (See home wiki)

[secondary colors, backbutton, emptystate](https://github.com/Noava-Dev/noava/commit/22cb818361011b372b3f29f3b22841ed78ab31d2)
- Added `<BackButton/>` component
- Added secondary colors to tailwind config
- Added `<EmptyState/>` component for empty search results

[modal fixing, add translations, colors](https://github.com/Noava-Dev/noava/commit/63753424bc363f5f8036cffc6c539d63218f15af)
- Always assume there is an easy built-in way to do anything related to flowbite (Scroll down the pages in components and scan for what you need or use CTRL+F)
- Use "dismissible" in Modals to show a close button "X" in the top right and "popup" prop to create action popups
- Use namespace level language references for common translation like close, yes, delete, ... (e.g. "common:actions.close")
- Always refer to already created components and pages and copy components and designs that are similar to what you're making

[move language keys to common, remove  dupes](https://github.com/Noava-Dev/noava/commit/5d2211a7e544f514477b1663ccf116cc273ffbd2)
- Prevent any duplicate language keys
- Always check common for already existing duplicate keys (like actions: "Delete", "Update", "Cancel")
- After generating your language json file check for duplicates and move any keys logically to common if they do not exist yet

[refactored schools backend](https://github.com/Noava-Dev/noava/commit/c98218b4c2f6fb46e71f15519d3a188c1b284d09)
- Use already existing features as an example for both your frontend and backend to keep everything streamlined
- Do not trust AI to show you the best way to do something, use it as inspiration if you don't know how to start or what to do next
- Do not copy paste AI generated code. Write it out yourself so you are aware of what is being written and can catch mistakes
- DTO's should only have a Request and Response DTO
- Respect Controller-Service-Repository hierarchy (Controller = receiving and sending data, Service = Manipulating, transforming, preparing data, Repository = Database interaction only)
- Use try-catches and logical exception handling
- Split up logic if something becomes too complex or big
- Do not overuse navigation properties. Always think about why you do something and don't blindly add things just because AI said so
- PLEASE TALK TO YOUR FELLOW TEAM MEMBERS IF YOU HAVE QUESTIONS OR NEED HELP THERE IS NO SHAME IN IT