# Dashboard Filter Table — Tableau Extension (v2)

A table extension that renders a worksheet's summary data with a filter
control above each column header — and unlike the first version, these
filters drive **real Tableau filters** that affect the whole dashboard, not
just this table. Date columns get a two-handle range slider instead of a
text box. There's also a one-click CSV export of whatever's currently
showing.

## What's different from the first version
- Typing in a column filter now calls Tableau's filter API, so every other
  worksheet on the dashboard that shares that field name updates too.
- Date / date-time columns show a **slider** with two handles (drag to set
  a start and end date) instead of a text box.
- **Export CSV** button downloads exactly what's on screen (current filters
  + current sort).
- A small badge shows how many filters this extension currently has active,
  and filtered columns get a dot next to their header.
- **Reset filters** clears every filter this extension applied — on this
  sheet and on any other sheet it touched — and snaps sliders/text boxes
  back to blank.

## Files
- `manifest.trex` — the extension manifest
- `index.html` — the extension itself (all HTML/CSS/JS in one file)
- `icon.png` — small icon used in Tableau's extension picker

## One-time setup

1. **Download the Extensions API JS file** and save it next to `index.html`
   as `tableau.extensions.1.latest.min.js`:
   https://github.com/tableau/extensions-api/blob/master/lib/tableau.extensions.1.latest.min.js

2. **Fill in the manifest.** Open `manifest.trex` and update `<author>`
   with your name/email/org.

## Testing locally (Desktop)

Current versions of Tableau Desktop **no longer accept `file://` URLs** —
you'll get "URLs must point to https:// or http://localhost locations."
So the extension needs to be served from a tiny local web server instead:

1. Open a terminal/Command Prompt and `cd` into this folder:
   ```
   cd path\to\tableau-dashboard-filter-table
   ```
2. Start a local server (pick whichever you have installed):
   ```
   python -m http.server 8765
   ```
   or, with Node.js:
   ```
   npx http-server -p 8765
   ```
   Leave that window running — closing it stops the server.
3. `manifest.trex` is already set to `http://localhost:8765/index.html`
   (matching port 8765 above — change both if you use a different port).
4. In a dashboard, drag an **Extension** object onto the canvas → **My
   Extensions** → **Access Local Extensions** → select `manifest.trex`.
5. Windows may prompt a firewall dialog the first time — allow it on
   private networks.

## Deploying to Server / Cloud

Requires real HTTPS hosting (GitHub Pages, S3 + CloudFront, Netlify, an
internal web server, etc.) — `http://localhost` only works for local
Desktop testing. Once hosted:

1. Update `<url>` in `manifest.trex` to the live HTTPS URL of `index.html`.
2. The site admin needs to allow the extension's domain under **Settings →
   Extensions** on Server/Cloud (or add it to the trusted list if the site
   is locked to "safe list only").
3. Distribute the `.trex` file the same way — Extension object → My
   Extensions → local file → pick the `.trex`.

## How filtering works

- **Text/number columns**: typing filters using a case-insensitive
  "contains" match, then applies that as a real categorical filter
  (`applyFilterAsync`) to every worksheet on the dashboard that has a
  column with the same field name. Clearing the box removes the filter
  entirely (`clearFilterAsync`).
- **Date columns**: drag either handle to set a start/end date; releasing
  the handle applies a real range filter (`applyRangeFilterAsync`) the same
  way. Dragging both handles back to the full range clears the filter.
- Filters only propagate to sheets that have a field with the **exact same
  name**. If two sheets use differently-named fields for what's
  conceptually the same data, they won't filter together automatically.
- The "contains" match is built from a running list of values the
  extension has seen for that column since the sheet was selected (it only
  grows, never shrinks), so narrowing a filter and then widening it again
  won't lose values that got hidden along the way.

## Notes / things you may want to tune

- **Data volume**: pulls full summary data (`maxRows: 0`). For worksheets
  with tens of thousands of rows, consider capping this, since it all
  renders as plain HTML rows.
- **Sort** is a local, client-side convenience — it doesn't change any
  Tableau filter, just the on-screen row order (and what CSV export uses).
- **CSV export** always exports the *formatted* values shown in the table
  (currency symbols, date formats, etc.), reflecting current filters/sort.
- If a filter fails to apply on a particular worksheet (e.g. the field
  isn't filterable there, or it's a table calculation), that failure is
  logged to the browser console and silently skipped — other sheets still
  get filtered normally.
