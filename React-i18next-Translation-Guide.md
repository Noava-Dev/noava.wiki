# React i18next – Translation Guide

Noava uses **i18next** with **react-i18next** to manage translations and support multiple languages. All translations are stored in JSON files organized by language and namespace for consistent usage across the app.

---

## Translation File Structure

All translation files live in the `public/locales` folder, organized by language and namespace:

```
public/locales/
├── en/
│   ├── common.json
│   ├── faq.json
├── nl/
│   ├── common.json
│   ├── faq.json
└── fr/
    ├── common.json
    ├── faq.json
```

- **Namespaces** (JSON files) group translations by domain or feature, e.g., `common.json` for general UI text, `faq.json` for FAQ content, etc.
- Add new namespaces as needed for new features.

---

## Adding a New Language

1. **Create a folder** for the new language inside `public/locales/`, e.g., `public/locales/de/`.

2. **Copy existing JSON files** from another language (e.g., `en/`) into the new folder.

3. **Translate all keys** in each JSON file, keeping the same structure.

4. **Test the new language** in the application to ensure all translations appear correctly.

---

## Translation Rules

- **Namespaces:** Use one JSON file per feature or domain (e.g., `common.json`, `faq.json`, `auth.json`).  
- **Nested keys:** Keep translations structured hierarchically for clarity and maintainability.  
- **Consistency**: All languages must contain the same keys to ensure proper fallback.
- **Fallback language**: English (en) is always used as the default when a key is missing in another language.
- **Interpolation**: Use {{variable}} for dynamic values, e.g., "welcomeUser": "Welcome {{name}}!".

---

## Using Translations in Components

Import and use the `useTranslation` hook from `react-i18next`:

```tsx
import { useTranslation } from 'react-i18next';

function LoginPage({ userName }: { userName: string }) {
  const { t } = useTranslation('auth');

  return (
    <div>
      <h1>{t('login.title')}</h1>
      <input placeholder={t('login.email')} />
      <button>{t('login.button')}</button>
      <p>{t('welcomeUser', { name: userName })}</p>
    </div>
  );
}
```

---

## Configuration (Adding a New Namespace)

To add a new namespace for a feature:

1. **Create a JSON file** in each language folder, e.g., `public/locales/en/newFeature.json`.

2. **Add the namespace** to the `ns` array in your `i18n.js` configuration:

```javascript
i18n.init({
  ns: ['common', 'faq', 'auth', 'newFeature'],
  defaultNS: 'common',
  fallbackLng: 'en',
  // ...other config
});
```

3. **Use the new namespace** in components:
```tsx
const { t } = useTranslation('newFeature');
```