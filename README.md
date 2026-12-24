# High Tide Pacific

GitHub Pages site for **High Tide Pacific LLC**.

**Live site:** https://high-tide-pacific.github.io/

Dice Royalty documentation lives at https://high-tide-pacific.github.io/dice-royalty-docs/

## GitHub Pages Configuration

This site is served by GitHub Pages from the `main` branch root directory.

**To enable (if not already):**
1. Go to the repository **Settings** → **Pages**
2. Under **Source**, select **Deploy from a branch**
3. Choose branch **main** and folder **/ (root)**
4. Click **Save**

The `.nojekyll` file is present so GitHub serves files as-is without Jekyll processing (including `app-ads.txt`).

## Site Structure

```
/
├── index.html                 # High Tide Pacific landing page
├── app-ads.txt                # AdMob app-ads.txt
├── .nojekyll                  # Disable Jekyll
├── README.md                  # This file
└── dice-royalty-docs/         # Dice Royalty documentation
    ├── index.html             # Docs home
    ├── privacy/
    │   └── index.html         # Privacy Policy
    ├── assets/
    │   └── style.css          # Shared stylesheet
    └── 404.html               # Docs 404 page
```

## Adding a New Dice Royalty Documentation Page

1. **Create a directory** under `dice-royalty-docs/` (e.g., `support/`, `terms/`, `faq/`)

2. **Create `index.html`** inside that directory using this template:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>PAGE TITLE - Dice Royalty</title>
  <meta name="description" content="PAGE DESCRIPTION">
  <link rel="stylesheet" href="../assets/style.css">
</head>
<body>
  <header class="site-header">
    <h1><a href="../">Dice Royalty</a></h1>
  </header>
  <nav class="site-nav">
    <ul>
      <li><a href="../">Home</a></li>
      <li><a href="../privacy/">Privacy Policy</a></li>
      <!-- Add link to new page here in all nav sections -->
    </ul>
  </nav>
  <main class="content">
    <h1>PAGE TITLE</h1>
    <!-- Page content here -->
  </main>
  <footer class="site-footer">
    &copy; 2026 High Tide Pacific
  </footer>
</body>
</html>
```

3. **Update the navigation** in all existing Dice Royalty pages:
   - `dice-royalty-docs/index.html`
   - `dice-royalty-docs/privacy/index.html`
   - `dice-royalty-docs/404.html`
   - Any other existing pages

   Add a link in the `<nav class="site-nav">` section:
   ```html
   <li><a href="NEW-SLUG/">Page Title</a></li>
   ```
   (Use `../NEW-SLUG/` from subpages)

4. **Add link on the docs home page** in the `<ul class="doc-list">` section of `dice-royalty-docs/index.html`

5. **Commit and push** to `main`

## Notes

- Dice Royalty doc links are relative and work under `/dice-royalty-docs/`
- No build step required—edit HTML files directly
- No JavaScript required to view the site
- No external scripts, trackers, or cookies
