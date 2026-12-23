# Synergia user guide

The how-to guide for people who use [Synergia](https://app.thesynergy.network), in English and Dutch.
Published at **https://docs.thesynergy.network** with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and GitHub Pages.

## Change a page

The pages are plain Markdown files:

- English: `docs/en/`
- Dutch: `docs/nl/` (same file names as English)
- Screenshots: `docs/assets/screenshots/en/` and `docs/assets/screenshots/nl/`

You can edit a page straight on github.com (the pencil icon). When the change lands on `main`, the site updates itself within a few minutes (see the **Actions** tab).

## See it on your computer

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

Then open http://127.0.0.1:8000 (Dutch: http://127.0.0.1:8000/nl/).

## Screenshots

The screenshots come from a local copy of Synergia filled with the demo data (synergia-backend `bin/scripts/seed-demo.js`), logged in as the demo people Sanne (organiser) and Noor (member). All names and texts in them are invented.

In the English pictures, the blue numbers match the numbered steps under each picture (`<div class="marks" markdown>` in the page).
The English pages were rewritten first; the Dutch pages still have the older text and pictures.

## Settings

- `mkdocs.yml`: menu, languages, look.
- `docs/stylesheets/synergia.css`: Synergia colours and the Figtree font (served from this site, no Google Fonts).
- `docs/CNAME`: the web address, docs.thesynergy.network.
- `.github/workflows/publish.yml`: builds and publishes the site.
