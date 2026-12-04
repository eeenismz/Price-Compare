# price-compare

A browser-based tool for comparing product prices — physical items or e-commerce
products — factoring in common promotion types (BOGO, bundle deals, etc.) and
shipping fees, to find the actual cheapest option per unit.

## What it does

- The home screen is the comparison. Offers of the same product are grouped
  and ranked cheapest-per-unit first, with a relative-cost bar and how much
  more each one costs than the best ("+THB1.53 vs best"). Tap an offer to
  edit or remove it. A product with one offer, or with offers in units that
  can't be compared (ml vs pieces), shows a note instead of a false winner.
  Each offer row shows its shop (Shopee, Lazada, …) when one is set.
- Add an offer from the bottom sheet (a side column on wide screens): product,
  price, size and unit (ml, L, g, kg, piece, sheet). A live Preview shows the
  price per unit before you add it. On phones no field is focused when the
  sheet opens, so the keyboard only comes up when you tap a field.
- Offers only compare when their product names match exactly. Under Product,
  "Same product as …" offers a saved product whose name is (almost) fully
  inside the one you have, and "Shorter:" offers a brand + product version of
  a long shop title. Both are one tap and never applied by themselves.
- Shop, pack count, shipping fee, discount and promotion sit behind one
  "Shop, pack, shipping, promotion" line. Promotions: Buy 1 Get 1 Free, 2nd
  item 50% off, Buy 3 Pay for 2, a fixed bundle price, or a fixed price for
  the 2nd item. Price is always the sticker price for one purchase; the app
  works out the real cost per unit: promotion, plus shipping, minus any
  discount (voucher, shop code, coins) on the whole order.
- Barcode entry: "Scan barcode" reads a product barcode with the camera, or
  you type the digits. It fills product name, size and unit, never the price.
  The app remembers each barcode when you add the offer, so the same product
  in another shop fills in instantly with the same name. A barcode seen for
  the first time is looked up in the free Open Food Facts database. Camera
  scanning uses the browser's built-in barcode reader: Chrome on Android and
  macOS. Safari on iPhone, Firefox and Chrome on Windows get the number field only.
- Photo entry: snap a shelf price tag, upload a screenshot of a shopping app
  (the picture button in the bottom bar goes straight there), or paste one,
  and the app fills in what it can read. Text is read in your own browser
  with Tesseract.js, so the photo never leaves your device. Screenshots are
  read at full size in grayscale (2-4 s each once the reader is loaded).
  - Shopee and Lazada product pages fill name, price, size, box count and the
    shop; gift values, instalments and promo lines are never taken as the
    price. When the price sign is read as an "8" (often on Lazada), the price
    stays blank rather than guessed.
  - A blank price is outlined with "Not read from the photo. View photo".
    Tap the thumbnail (or that link) to see the photo full size, with what was
    filled shown along the bottom; tap the photo to zoom.
  - After adding an offer from a screenshot, the sheet stays open for the next
    screenshot of the same product (Next screenshot / Undo / Done).
  - On in-store tags it often can't read very large price digits, so expect
    to type the price.
- Photo and barcode fills never overwrite what you typed, and each filled
  field is marked "from photo" or "from barcode" until you edit it.
- Product name and unit remember your last entry. Unusually large sizes
  (Liters typed instead of Milliliters) get a non-blocking warning.
- Everything is compared in one currency, set with the "in THB" chip in the
  header (THB/MYR/SGD/USD/PHP/VND/IDR). There is no conversion.
- Removing an offer, or "Clear all offers" in the header menu, gives a
  5-second Undo instead of a confirmation dialog.
- Offers, the currency and saved barcodes are kept in your browser's local
  storage. There are no accounts and no server-side data.

## Setup

Requires a PHP server (7.4 or newer; production runs 7.4). The only PHP is
`index.php`, with no database or server-side config.

1. Copy the project folder into your MAMP `htdocs/` directory (or copy just
   `dist/` for a deploy-ready, self-contained version).
2. Start MAMP and visit the project in your browser, e.g.
   `http://localhost:8888/workplaces/price-compare/` (adjust the port to your
   MAMP config).
3. No build step, no dependencies to install — it's plain HTML/CSS/JS/PHP.

### Deploying

- Upload `dist/`. After changing any CSS or JS, bump the `?v=` stamp on every
  asset link in `index.php` (currently `?v=8d2`), or Cloudflare and browsers
  keep serving the old file for hours.
- Camera barcode scanning needs HTTPS (or localhost).
- iPhone and iPad need iOS/iPadOS 15.5 or newer: the sheet and the photo viewer rely on the `inert`
  attribute to keep the page behind them out of reach.
- The app contacts outside sites only in these cases:
  - Fonts from Google Fonts on every page load.
  - First photo: the Tesseract.js script and engine from `cdn.jsdelivr.net`,
    and Thai/English language data from `tessdata.projectnaptha.com`. No
    image data is sent anywhere.
  - A barcode not saved before: the barcode number goes to
    `world.openfoodfacts.org`, which also sees the visitor's IP address and
    browser. No cookies or referrer are sent. Product data from Open Food
    Facts is under the Open Database License.
- If you ever add a Content-Security-Policy or Permissions-Policy, allow those
  hosts (`connect-src https://world.openfoodfacts.org` for the lookup) and
  `camera=(self)`.

## Project structure

- `index.php`, `css/style.css`, `js/app.js` — the app itself
- `js/barcode.js` — barcode check digit, saved barcodes, Open Food Facts lookup
- `js/ocr-extract.js` — turns text read from a photo into form fields (pure
  rules, no network)
- `dist/` — self-contained, deploy-ready copy of the app (upload this;
  excludes dev-only files)
- `tests/` — dev-only, not in `dist/`. Open each through MAMP:
  `barcode-test.html` (look for "ALL PASS"; its camera part needs Chrome),
  `ocr-extract-test.html` ("ALL PASS"), `edit-rename-test.html`,
  `mobile-overflow-test.html`, and sample images in `ocr-fixtures/`
- `design-plan-phase4c.md`, `design-preview-phase4c.html`,
  `design-plan-phase5.md`, `design-preview-phase5.html` — design references
  (not deployed)
- `todo.md` — task tracker
- `memory.md` — project decisions and gotchas log
