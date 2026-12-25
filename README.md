# فتّاك — Fatak menu

Digital menu for **فتّاك**, a smash burger and fried chicken shop: every item and price, search, a cart with a running total, and an order that goes to the shop on WhatsApp. It installs on a phone and keeps working offline.

**Live:** https://tarek-hossam-telecom.github.io/fatak/

Built by Tarek Hossam. This is an unofficial preview, not the shop's own page.

## How it is built

- Hand-written HTML, CSS and JavaScript, no framework and no build step.
- `menu.json` holds every item and price; the page reads it, so prices change in one place.
- `sw.js` and `manifest.json` make it installable and usable offline.
- `admin/` is the owner's side: one Google Sheet row per item (price, sizes, sold out, hidden, image) and a standalone Google Apps Script that publishes that sheet to the site. The owner edits a sheet; nobody has to touch the code.
