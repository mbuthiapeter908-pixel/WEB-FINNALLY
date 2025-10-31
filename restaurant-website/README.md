
# Restaurant Website

Simple static restaurant website — HTML, CSS and JavaScript. Built as a small demo with pages for home, menu, gallery, about and contact.

## What this is

This repository contains a small, static restaurant website. It's intended as a starter template or a learning project.

## Project structure

```
restaurant-website/
  index.html        # Home page
  menu.html         # Menu page
  about.html        # About / story
  gallery.html      # Photo gallery
  contact.html      # Contact form / info
  css/
    style.css       # Main stylesheet
  js/
    main.js         # Site JavaScript
  images/           # Image assets
  README.md         # This file
  CONTRIBUTING.md   # Contribution guidelines
  LICENSE           # Project license
  serve.ps1         # PowerShell helper to run a local server
  serve.bat         # Windows .bat helper to run a local server
```

## Quick preview

Option A — open directly in the browser (Windows PowerShell):

```powershell
# Open index.html with the default browser
start .\index.html
```

Option B — use the included helper script (recommended for fetch/XHR or service-worker testing):

PowerShell:

```powershell
# From the repo root
.\serve.ps1
```

Command Prompt:

```powershell
serve.bat
```

Or run a simple Python server directly:

```powershell
python -m http.server 8000
# then open http://localhost:8000
```

If you use VS Code, the Live Server extension provides a convenient preview with auto-reload.

## GitHub Pages / Live demo

You can publish this site using GitHub Pages (good for demos):

1. Push the repo to GitHub.
2. In the repository Settings → Pages, choose the branch (e.g., `main`) and the root folder (`/`), then save.
3. GitHub provides the published URL (usually `https://<your-username>.github.io/<repo-name>/`).

Notes:
- If you want to publish from the `docs/` folder, move the site files into `docs/` or configure the Pages source accordingly.
- If you plan to use relative paths for images and assets, GitHub Pages works out of the box when publishing from the root.

## Screenshots

Add screenshots in `images/` and reference them here to show the site (replace placeholders below):

![Home page preview](images/screenshot-home.png)
![Menu page preview](images/screenshot-menu.png)

If you want, I can add example screenshots (placeholders) for you — tell me which pages to capture.

## How to add menu items

Typical pattern (example markup in `menu.html`):

```html
<ul class="menu-list">
  <li class="menu-item">
    <h3 class="dish">Margherita Pizza</h3>
    <p class="desc">San Marzano tomatoes, fresh mozzarella, basil</p>
    <span class="price">$12</span>
  </li>
  <!-- repeat -->
</ul>
```

To add an item, edit `menu.html` and add another `<li class="menu-item">` block following the existing pattern. To keep layout consistent, update `css/style.css` rather than adding inline styles.

If you'd prefer a data-driven approach, we can move menu items into a JSON file and render them with a small script in `js/main.js`.

## Responsive tips

- Use a mobile-first CSS approach: start with base styles, then add media queries for larger widths.
- Example breakpoint in `css/style.css`:

```css
@media (min-width: 768px) {
  /* tablet+ styles */
}
@media (min-width: 1024px) {
  /* desktop styles */
}
```

- Use flexible units (%, rem) and max-width containers to avoid overflow.
- Test with browser devtools device toolbar and on real devices when possible.

## How to edit

- HTML: edit the `.html` files at the repo root
- Styles: edit `css/style.css`
- JS: edit `js/main.js`
- Images: add or replace files in `images/`

## Contributing

See `CONTRIBUTING.md` for contribution guidelines, issue and PR workflow, and code style.

## License

This project includes a `LICENSE` file. By default it contains the MIT license — replace author/year if needed.

## Contact / Contributors

Add contributor names and contact info in `CONTRIBUTING.md` or update this section when you have real data.
