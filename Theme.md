# Dark / Light Mode

Noava supports Dark and Light Mode using a custom `ThemeContext`. This context exposes a `theme` variable containing the current theme `('light' | 'dark')` and a `toggleTheme()` function to switch between themes at runtime.

The theme is persisted in `localStorage`, applied via the `dark` class on `<html>`, and falls back to the user’s system preference if no saved theme exists.

---

## How it works

Theme handling is centralized in `ThemeContext` and `ThemeProvider`.

Key behaviors:
- The theme is resolved on first load:
  - Uses the value stored in `localStorage` if present
  - Otherwise falls back to `prefers-color-scheme`
- The active theme is applied by toggling the `dark` class on `document.documentElement`
- TailwindCSS `dark:` variants rely on this class
- Theme changes are persisted automatically

There should be **no manual theme logic** outside of this context.

---

## ThemeProvider

`ThemeProvider` must wrap the application (usually at the root level).  
All components that use `useTheme` depend on this provider.

```tsx
<ThemeProvider>
  <App />
</ThemeProvider>

```

---

## Toggling the theme
Do not implement custom toggle buttons unless necessary.  
Use the shared `<ThemeButton />` component to ensure consistent UI and behaviour.

```tsx
import { ThemeButton } from '@/components/ThemeButton';

<ThemeButton />
```
`<ThemeButton />` internally uses `useTheme` and is the preferred way to toggle the theme across the application.

---

## Styling guidelines
- Always use Tailwind's `dark:` variants
- Do not hardcode colors based on theme
- Do not conditionally branch on `theme` for styling unless unavoidable

Example:
```tsx
<div className="bg-white text-black dark:bg-neutral-900 dark:text-white">
  Content
</div>

```

---

## Persistence and system preference
- Theme choice is saved in `localStorage`
- If no saved value exists, the system theme is used