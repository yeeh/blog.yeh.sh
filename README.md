# blog.yeh.sh

Source for <https://blog.yeh.sh>.

Personal static blog built with Astro and deployed to GitHub Pages.

## Structure

- `_posts/` — Markdown blog posts
- `about/` — standalone pages (`index`, `skins`, `link`, `log`, `privacy`)
- `src/` — Astro layouts, components, pages, and content loader (`src/lib/content.js`)
- `public/` — static assets (`/assets/css.css`, favicons, `CNAME`, `robots.txt`, historical `uploads/`)
- `scripts/flatten-html-routes.js` — flattens `*.html/index.html` build outputs to `*.html`

## Local development

- Node.js 22+
- Install: `npm install`
- Dev server: `npm run dev`
- Build: `npm run build` (outputs to `dist/`)

## Deployment

Pushes to `main` deploy automatically via GitHub Actions (`.github/workflows/pages.yml`) to GitHub Pages.

## Notes

- Comments are embedded via giscus (`data-mapping="url"`).
- `package.json` temporarily overrides transitive dependencies under `astro -> svgo` (`css-what`, `css-select`, `domutils`) to address upstream security advisories. Remove these overrides once `svgo` natively upgrades to `css-what >= 8.1.0`, `css-select >= 7.0.0`, and `domutils >= 4.1.2`.

## License

- Code: [MIT](LICENSE)
- Non-code content: [CC BY-NC-ND 4.0](CONTENT-LICENSE.md)
