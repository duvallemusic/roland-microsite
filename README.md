# Bruno Costa × Roland Microsite

Static application microsite and Roland Cloud lifecycle campaign package.

## Live site

Deployed automatically to GitHub Pages via GitHub Actions on every push to `main`:

**https://duvallemusic.github.io/roland-microsite/**

## Open locally

Double-click `index.html`, or run a local server from this folder:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

Read `CURSOR-CONTEXT.md` before editing in Cursor.

## Deploy

Push to `main` triggers `.github/workflows/deploy-pages.yml`.  
You can also run the workflow manually from the **Actions** tab (`workflow_dispatch`).

## Embedded media

The main page includes responsive TikTok and Instagram embeds for:

- SP-404MKII review
- Nintendo DS talkbox experiment
- SP-404MKII beat-making workflow
- Xiaomi commercial reel
- Vans commercial reel
- Discovery Kids commercial reel

Because these are third-party embeds, test them on the final deployed HTTPS URL. Direct links are included as fallbacks.
