# Dark Mode Guide

## How It Works
User clicks toggle → Theme changes → `<html class="dark">` → All `dark:` classes activate


## Page Template
```jsx
function MyPage() {
  return (
    <>
      <Header />
      
      {/* Always dark */}
      <section className="bg-gray-900 py-16">
        <h1 className="text-white">Title</h1>
        <p className="text-gray-300">Description</p>
      </section>

      {/* Content - switches - this is the correct way for supporting both light and dark */}
      <section className="bg-white dark:bg-gray-900 py-16 min-h-screen">
        <div className="container mx-auto px-4 max-w-4xl">
          <h2 className="text-gray-900 dark:text-white">Section</h2>
          <p className="text-gray-700 dark:text-gray-300">Content</p>
        </div>
      </section>

      <Footer />
    </>
  );
}
```


***
## Examples
See `Home.tsx` and `FAQ.tsx` for working examples. (Or ask Brent)

