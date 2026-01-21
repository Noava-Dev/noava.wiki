# React i18next - Translation Guide

This guide explains how to manage and use translations in our React application with i18next and react-i18next.

---

## Translation File Structure

All translation files are located in the `public/locales` folder, organized by language and namespace:

```
public/locales/
├── nl/
│   ├── common.json
│   ├── faq.json
├── en/
│   ├── common.json
│   ├── faq.json
└── fr/
    ├── common.json
    ├── faq.json
```

### Namespaces

- **common.json** - General translations (navigation, actions, validation)
- **faq.json** - FAQ-specific translations
- **auth.json** - Authentication-related translations

For new features, you can **add a new JSON file** to keep translations organized.

### Add namespaces to i18n.js in the root of the frontend.

---

## Structure Within JSON Files

**Always use a nested structure** for better organization:

```json
{
  "login": {
    "title": "Login",
    "subtitle": "Sign in to your account",
    "button": "Sign in",
    "email": "Email address",
    "password": "Password"
  },
  "errors": {
    "required": "This field is required",
    "invalidCredentials": "Invalid credentials"
  }
}
```

**Advantages:**
- Clear structure
- Logical grouping of related translations
- Easier to maintain
- Avoids conflicts between keys

---

## Best Practices

### 1. One namespace per JSON file
Keep translations logically grouped by domain/feature.

### 2. Use nested keys
```json
// Good
{
  "login": {
    "title": "Login",
    "button": "Sign in"
  }
}

// Avoid
{
  "loginTitle": "Login",
  "loginButton": "Sign in"
}
```

### 3. Consistent keys across all languages
All languages must contain **exactly the same keys** for proper fallback.

```json
// nl/common.json
{
  "actions": {
    "save": "Opslaan",
    "cancel": "Annuleren"
  }
}

// en/common.json
{
  "actions": {
    "save": "Save",
    "cancel": "Cancel"
  }
}
```

### 4. Use interpolation for dynamic values
```json
{
  "welcomeUser": "Welcome {{name}}!",
  "itemsCount": "{{count}} items found"
}
```

### 5. Fallback language
English (`en`) is always used as fallback for missing translations.

---

## Usage in Components

### 1️. Single Namespace

```tsx
import { useTranslation } from 'react-i18next';

function LoginPage() {
  const { t } = useTranslation('auth');

  return (
    <div>
      <h1>{t('login.title')}</h1>
      <input placeholder={t('login.email')} />
      <button>{t('login.button')}</button>
    </div>
  );
}
```

**Explanation:**
- `t()` automatically uses the `auth.json` namespace
- Nested keys are accessed as `login.title`, `login.button`, etc.

---

### 2️. Multiple Namespaces

```tsx
import { useTranslation } from 'react-i18next';

function Dashboard() {
  const { t } = useTranslation(['common', 'faq']);

  return (
    <div>
      <h1>{t('common:app.title')}</h1>
      <button>{t('common:actions.save')}</button>
      <p>{t('faq:title')}</p>
    </div>
  );
}
```

**Explanation:**
- Load multiple namespaces at once: `['common', 'faq']`
- Use `namespace:key` syntax: `common:app.title`
- First namespace is the default (optional to omit prefix)

---

### 3️. Interpolation (Dynamic Values)

**JSON:**
```json
{
  "welcomeUser": "Welcome {{name}}!",
  "search": {
    "noResults": "No results found for \"{{searchTerm}}\""
  },
  "validation": {
    "minLength": "Minimum {{count}} characters required"
  }
}
```

**Component:**
```tsx
import { useTranslation } from 'react-i18next';

function SearchResults({ searchTerm, userName }) {
  const { t } = useTranslation('common');

  return (
    <div>
      <p>{t('welcomeUser', { name: userName })}</p>
      <p>{t('search.noResults', { searchTerm })}</p>
      <small>{t('validation.minLength', { count: 8 })}</small>
    </div>
  );
}
```

**Output:**
```
Welcome Alice!
No results found for "react hooks"
Minimum 8 characters required
```

---

## Configuration (i18n.js)

```javascript
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import Backend from 'i18next-http-backend';

i18n
  .use(Backend)
  .use(initReactI18next)
  .init({
    lng: 'en',                          // Default language
    fallbackLng: 'en',                  // Fallback language
    
    ns: ['common', 'faq', 'auth'],      // Available namespaces
    defaultNS: 'common',                // Default namespace
    
    debug: false,                        // Debug mode (disable in production)
    
    interpolation: {
      escapeValue: false,               // React already escapes automatically
    },
    
    backend: {
      loadPath: '/locales/{{lng}}/{{ns}}.json',  // Path to JSON files
    },
  });

export default i18n;
```

---

## Quick Reference

| Scenario | Code |
|----------|------|
| Single namespace | `const { t } = useTranslation('auth');` |
| Multiple namespaces | `const { t } = useTranslation(['common', 'auth']);` |
| Get translation | `{t('login.title')}` |
| With namespace prefix | `{t('auth:login.title')}` |
| With variables | `{t('welcomeUser', { name: 'Alice' })}` |
| Multiple variables | `{t('greeting', { name: 'Bob', time: 'morning' })}` |

---

## Checklist for New Features

- [ ] Add new keys to **all languages** (nl, en, fr)
- [ ] Use **nested structure** for organization
- [ ] Choose the right **namespace** (or create a new one)
- [ ] Test translations in **all languages**
- [ ] Use **interpolation** for dynamic values
- [ ] Update this documentation if needed

---

## Adding a New Language

1. **Create a new folder:**
   ```
   public/locales/de/
   ```

2. **Copy all JSON files:**
   ```
   public/locales/de/common.json
   public/locales/de/faq.json
   public/locales/de/auth.json
   ```

3. **Translate all keys** (keep the structure!)

4. **Test the new language** in the application

---

## More Information

- [react-i18next Documentation](https://react.i18next.com/)
- [i18next Documentation](https://www.i18next.com/)