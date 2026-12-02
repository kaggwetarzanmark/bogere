# Bogere Foundation

Astro project for the Bogere Foundation site, migrated from the original standalone HTML page.

## Development

Requires Node.js 22.23.4 or newer.

```sh
npm install
npm run dev
```

Create a production build with `npm run build`, then preview it with `npm run preview`.

## Project structure

- `src/pages/index.astro` assembles the page from reusable section components.
- `src/components/` contains the shared header and footer, hero, feature ribbon, and content sections.
- `src/layouts/BaseLayout.astro` provides the shared document shell and metadata.
- `src/styles/global.css` contains the original site-wide styles and responsive rules.
- `public/images/` contains the images extracted from the original page.
- `src/pages/` contains the homepage, blank section/legal page routes, and blank 404 route.

The original `bogere-v2-2-bold-corporate.html` is kept unchanged.

The policy routes are empty placeholders and need reviewed, site-specific legal text before advertising or public launch.
