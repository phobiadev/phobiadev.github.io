# Oxford Evensong static site

This is a backend-free static version of the Oxford Evensong schedule.

## Files

- `index.html` — the website.
- `data/schedule.json` — all editable schedule data.

## Updating the schedule

For most corrections, edit only `data/schedule.json`.

- Standard weekly services are in each college's `pattern` array.
- Term-specific exceptions are in `overrides.<termId>`.
- Add future terms to the top-level `terms` array.
- The site assumes standard weekly patterns apply in every listed term unless an override cancels, replaces, or adds a service.

Override examples:

```json
{ "date": "2026-11-01", "cancel": true, "note": "No public service." }
{ "date": "2026-11-08", "replace": true, "time": "18:00", "service": "Festal Choral Evensong", "special": true }
{ "date": "2026-12-01", "time": "21:00", "service": "Advent Compline", "special": true }
```

## Local preview

Because browsers often block `fetch()` from local files, preview the site with a tiny local server rather than double-clicking the HTML file:

```bash
cd oxford-evensong-site
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

The site also has a **Load local JSON** control for previewing a draft JSON file in your own browser before uploading it.

## Public updating workflow

With Cloudflare Pages, GitHub Pages, or Netlify, upload/commit a changed `data/schedule.json`. Visitors can click **Reload schedule data** to fetch the newest JSON without waiting for their browser cache to expire.
