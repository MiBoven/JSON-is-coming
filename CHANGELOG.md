# Changelog

### 0.6.1 — 2026-12-19 — Built-in examples, cleanup
- The five example JSONs are now built into the app: the welcome screen shows a "Show an example" row, and tapping one opens it in the editor (works offline too)
- Removed the `examples/` folder from the repo, since the examples now live in `app.js`
- Removed leftovers: the old root-level icon PNGs and `site.webmanifest` (duplicates of `icons/` and `manifest.json` since 0.5.1), and an empty `vendor/js-yaml/temp.tmp`

### 0.6.0 — 2026-12-19 — New subtitle, Graph/Table removed, bigger code window
- New subtitle: "But Friday is still on an Island" (header, About, manifest, Open Graph and the `meta.json` tagline shown on `apps.michels.world`)
- Removed the Graph and Table views — the app now has just Tree and Code
- The code window now fills the browser height from its top edge down to the footer, and re-sizes with the window, fullscreen and banners appearing above it
- The code window always shows a horizontal scrollbar, like the vertical one
- In fullscreen the layout drops the 720px max width and uses the whole screen width
- Native scrollbars and form controls now follow the dark theme

### 0.5.1 — 2026-12-03 — Icons folder, manifest.json, meta.json, Open Graph
- Moved the 5 PNG icons into an `icons/` subfolder, matching the rest of the suite (`favicon.ico` stays at the repo root); this is also what the `apps.michels.world` listing and other apps expect
- Renamed `site.webmanifest` back to `manifest.json` — the actual suite-wide name, confirmed via Scanager and Videcutto (my earlier assumption that `site.webmanifest` was the standard was wrong)
- Added Open Graph tags (`og:title`, `og:description`, `og:image`, `og:url`) plus a `<meta name="description">`, so link previews (e.g. WhatsApp) show the app icon and a description instead of a bare link
- Added a `meta.json` at the repo root (name, subdomain, tagline, description, icon, version, tags) — read by the `apps.michels.world` listing for this app's icon and description
- The About modal now shows the app logo above the title, matching Videcutto
- All icon references in `index.html` and `sw.js` updated to the new `icons/` paths

### 0.5.0 — 2026-12-03 — Header redesign to match the suite
- Header now uses the shared brand-block layout (logo + title/subtitle) used across the michels.world apps; clicking the logo/title area closes the current file or cancels a compare, acting as "Home"
- The fullscreen and menu header buttons now use SVG icons instead of the ⛶/⋮ text characters
- The dark/light mode toggle moved out of its own header button into the ⋮ menu (now the first item), matching the suite convention
- Purely structural/visual — no changes to editing, import/export, or storage behavior

### 0.4.1 — 2026-12-03 — Real PWA icons and manifest
- Added the real app icons: `favicon.ico`, `favicon-16x16.png`, `favicon-32x32.png`, `apple-touch-icon.png`, `android-chrome-192x192.png`, `android-chrome-512x512.png` — the app is now actually installable (Chrome requires real 192 and 512 icons, not just a manifest)
- Replaced the placeholder `manifest.json` with `site.webmanifest`, matching the naming used across the rest of the michels.world suite; `index.html` and `sw.js` updated to reference it
- Dropped the `share_target` block from the supplied manifest template — it's for receiving shared images, which this app has no handler for; can be added properly later if useful for JSON/CSV/XML/YAML files
- Changelog moved out of the README into this file, matching the rest of the suite

### 0.4.0 — 2026-09-04 — Installable as a PWA
- Made the app installable as a PWA: added `manifest.json` and a `sw.js` service worker for offline caching
- Added iOS "Add to Home Screen" meta tags
- Needed two icon files to actually become installable — now added in 0.4.1

### 0.3.1 — 2026-09-04 — Fix missing js-yaml script tag
- Fixed: the `js-yaml` vendor file was never actually loaded by the page — `index.html` was missing its `<script>` tag, so YAML import/export kept showing the "missing library" message even after the file was correctly placed in `vendor/js-yaml/`

### 0.3.0 — 2026-09-03 — Multi-format import/export via menu
- New header menu (⋮, top right): Import (auto-detecting multi-format), Export (JSON/CSV/XML/YAML), and About
- Import and the drag/drop zones now accept JSON, JSON5/JSONC, CSV, XML, and YAML, auto-detected by file extension
- The Code view and pasted JSON now tolerate comments and trailing commas (JSONC-style)
- Added CSV export/import (nested objects via dot-notation columns) and XML export/import (via the browser's native DOMParser/XMLSerializer, no extra library needed)
- Added optional YAML support via a vendored `js-yaml` — everything else works without it
- Compare now works across mixed formats too, since every format is parsed down to the same internal structure first
- Excel/.xlsx and OpenOffice/.ods were considered and intentionally left out

### 0.2.0 — 2026-09-03 — Undo/redo, autosave, compare, UX polish
- Undo/redo with full multi-step history, keyboard shortcuts included
- Autosave to `localStorage`; the current file is restored automatically on next visit
- Compare two JSON files: pick/drop two at once, or add a second file via the persistent post-load dropzone and choose "Compare" instead of "Replace" — shows a color-coded, path-by-path diff
- Graph view now auto-fits to the visible width on open and on tab switch, with manual +/−/Fit zoom controls
- Code view gets a dark theme that follows the app's Dark Mode
- Tabs reordered to Tree, Code (visually highlighted), Graph, Table
- Toolbar reworked: Copy/Download are now self-drawn SVG icon buttons, the close action is now a clearly labeled "Close file" button
- Click the filename in the toolbar to rename it
- Fixed a startup crash: the theme toggle referenced the Code editor variable before it was declared

### 0.1.0 — 2026-09-03 — Initial release
- Load via file upload/drag & drop, paste, or start a new empty JSON
- Four synchronized, editable views: Tree, Table, Code, Graph
- Type switching, key rename, add/delete keys and items from every view
- Live JSON validation with inline error messages
- Download as `.json` and copy to clipboard
- Five example JSON files covering flat, nested, array, deep, and edge-case structures
