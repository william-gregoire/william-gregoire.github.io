# William Gregoire — GitHub Pages Front-End Shell

This repository contains the initial visual facade and site structure for a professional personal website/blog focused on:

- Azure
- Sovereign cloud
- Enterprise cloud architecture

The current version intentionally uses **placeholder content only** (no real articles yet).

## Stack

This site uses **Jekyll** (GitHub Pages compatible) with reusable layouts/components:

- `_layouts/default.html`
- `_includes/header.html`
- `_includes/footer.html`
- `_includes/hero.html`
- `_includes/article-card.html`

## Local preview

### Option 1: With Jekyll installed

```bash
bundle install
bundle exec jekyll serve
```

Then open: `http://localhost:4000`

### Option 2: Static preview only

Because this is a static site, you can also open generated files directly after a build, or use a simple local web server.

## GitHub Pages deployment

1. Push to your GitHub repository.
2. In **Settings → Pages**, set source to:
   - **Deploy from branch**
   - Branch: `main` (or your default branch)
   - Folder: `/ (root)`
3. GitHub Pages will build and publish automatically.

## Where to add content later

- **Real blog posts**: add Markdown files in `_posts/` using Jekyll naming:
  - `YYYY-MM-DD-title.md`
- **Site metadata/title/description**: edit `_config.yml`
- **Homepage featured items**: edit the placeholder cards in `index.html`
- **Future logo/avatar**: replace the placeholder avatar blocks in:
  - `index.html` (hero)
  - `about.md`

## Notes

- Design direction: minimal, elegant, professional, consulting-style.
- Palette: neutral with subtle blue accents.
- Content is intentionally generic until real articles are ready.
