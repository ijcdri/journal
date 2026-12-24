# IJCRI and JLASPI website

Static, multi-page websites for the International Journal of Cross-disciplinary Research and Innovation (IJCRI) and the Journal of Legal Analysis, STEM and Pedagogical Innovation (JLASPI). Both journals are published by IJCRI Limited, registered in New Zealand.

## Structure

- `index.html`, `about.html`, `editorial-board.html`, `current-issue.html`, `archives.html`, `policies.html`, `submit.html`, `contact.html` — IJCRI website
- `jlaspi/` — JLASPI website: `index.html`, `current-issue.html`, `policies.html`, `contact.html`
- `assets/styles.css` — shared design system for both journals
- `assets/site.js` — mobile navigation and footer year
- `assets/ijcri-masthead.png` — IJCRI logo
- `assets/jlaspi-logo.png` — JLASPI logo
- `assets/favicon.svg` — site icon

## Publishing

The site is served by GitHub Pages from the `main` branch, root folder.

1. Commit changes to `main`.
2. Wait a few minutes for GitHub Pages to publish.
3. Check the site in a private browser window.

Live addresses:

- IJCRI: https://ijcdri.github.io/journal/
- JLASPI: https://ijcdri.github.io/journal/jlaspi/

## Updating the journals

- **New article:** add one numbered entry to the article list in `current-issue.html`, using the article's title, authors and DOI link.
- **New issue:** update the issue details in `current-issue.html`, add a row to `archives.html`, and update the issue facts on `index.html`.
- **JLASPI article:** add it to the JLASPI `current-issue.html` in the same way.

Each article is archived on Zenodo with a DOI, in the IJCRI or JLASPI community as appropriate.

## Contact

Editorial office: editor.ijcri@outlook.com
