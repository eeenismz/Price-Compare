Linear: Price Compare (https://linear.app/estains/project/price-compare-f18b26a9a174)
# Todo

## Done

### Phase 1 — MVP (manual entry only, no scraping)
- Set up project file structure (index.php, css/style.css, js/app.js, dist/)
- Build manual item entry form (name, price, currency, quantity), shared with Edit mode
- Build e-commerce link paste input — MVP scope: plain text field for the user's own reference only, no fetch/parsing wired up
- Build promotion selector UI (5 promo types + "no promotion"), with reveal-only-relevant-fields behavior
- Implement promotion math in js/app.js (BOGO free, 2nd item 50% off, buy 3 pay 2, fixed bundle price, 2nd item fixed price)
- Build merged item list + comparison view (grouped by currency, sorted cheapest-first, inline edit/remove)
- Implement "Best Value" highlight per currency group (including tie handling)
- Implement mismatched-currency warning/grouping (no conversion)
- Responsive styling (css/style.css), mobile-first with desktop two-column layout
- Sync dist/ as a self-contained deploy-ready copy (no dev-only files)
- QA pass: fixed mobile overflow bug with long unit labels/product names, added empty-product-name inline validation

### Phase 2 — Shopee/Lazada auto-fetch (fast-follow to Phase 1)
Goal: best-effort auto-fetch of product name/price/currency from a pasted Shopee/Lazada
link, layered on top of the working manual-entry MVP — never a blocker to manual entry.

- Built api/fetch-product.php: cURL fetch with realistic User-Agent, manual redirect
  loop (5-hop cap, SSRF allowlist re-checked on every hop), timeout + size caps
- Built domain-to-currency allowlist/map (Shopee/Lazada TH/MY/SG/PH/VN/ID)
- Built JSON-LD / OG tag / currency-symbol-regex parser for product name + price,
  with correct VND/IDR thousands-separator normalization
- Built manual fallback UI for when auto-fetch fails or returns partial data
- Wired the fetch trigger to the backend + parsers, non-destructive fill (never
  overwrites user-typed values, never blocks manual submission)
- Live manual QA pass against real Shopee/Lazada links (TH, MY, SG, VN, ID): Lazada
  auto-fetch works end-to-end (name via JSON-LD, price via a tracking-blob regex);
  Shopee is confirmed unfetchable (empty SPA shell) and is short-circuited rather
  than attempted
- Security review (SSRF allowlist correctness, redirect/timeout/size-cap handling,
  data-leakage, deployment readiness) — verdict: ship
- Fixed a real bug: a `shope.ee` shortlink redirecting to Shopee's own generic error
  page could bypass the short-circuit and return placeholder text as a product name

### Phase 2.5 — UX additions (requested mid-build, not in original scope)
- Added an optional shipping-fee field, factored into the per-unit effective price
  (divided by the unit count each promo type implies, so bundle math stays correct)
- Reframed the form as two entry paths: an auto-fetch action first, manual fields
  below a divider
- Replaced the plain paste-link entry point with a "Fetch from clipboard" button
  (Clipboard API), falling back to the manual paste field + button on denied
  permission, an unsupported browser, invalid/empty clipboard content, or a timeout
- Live-tested in browser (not just linted): clipboard timeout/fallback, the
  paste+fetch fallback path against the real backend, and the shipping-fee math/display

### Phase 3 — Dark redesign + single-currency simplification (requested mid-build)
- Product-designer produced a design plan + standalone preview (scanner/price-tag
  terminal concept, dark palette, Big Shoulders/IBM Plex Sans/IBM Plex Mono) — reviewed
  and confirmed before any production files were touched
- Removed per-item currency entirely: one global "Comparing in [THB ▾]" setting in
  the header instead, session-only in memory; comparison view is now a single flat
  sorted list (no currency grouping, no mismatch banner)
- Currency-mismatch handling on fetched items: still auto-fills name/price (never
  blocks), but flags a mismatch in the fetch-status message and tags the added item
  with a small persistent inline note (e.g. "Priced in MYR when added")
- Ported the full dark visual system into production (index.php/css/style.css):
  die-cut price-tag "Best Value" badge, bracketed mono promo chips, barcode-strip and
  tear-line dividers, scan-red/tag-gold accents, colored focus glows instead of grey
  shadows
- Live-tested in browser: card rendering, Best Value/shipping math, the header
  currency switcher re-rendering without reinterpreting existing items
- Fixed a real bug found post-redesign: `.toast` and `.field-row` both set an explicit
  `display`, which silently overrode the browser's default `[hidden]` behavior —
  the Undo toast never actually hid, and the bundle-promo fields showed regardless of
  promotion selected. Fixed with one defensive `[hidden] { display: none !important; }`
  rule rather than patching each element
- Fixed a real bug found via live user testing: the domain allowlist had a
  non-existent `shope.ee` instead of Shopee's actual native share-link domain
  `shp.ee` (e.g. `th.shp.ee`), so real Shopee shortlinks were wrongly rejected as
  "unsupported domain" instead of correctly short-circuiting with the expected
  "Shopee pages can't be read automatically" message

### Phase 3.5 — Post-redesign fixes and small UX requests
- Confirmed no regression: re-tested the exact Shopee link the user hit issues with
  directly against the endpoint and live in browser — correctly returns the expected
  "blocked" response with currency set from the domain; the earlier report was the
  Shopee-is-unfetchable behavior working as designed, not a new bug
- Live-verified Lazada auto-fetch still works end-to-end with a real product link
  pulled fresh from Lazada TH's sitemap (name + price filled in correctly)
- Product name now pre-fills with the last-added name on the next "Add Item" (instead
  of staying blank) — comparing multiple offers of the same product no longer means
  retyping the name each time; still fully editable for a different product
- Added a "Clear all" button (results toolbar, only shown when items exist) using the
  same non-blocking 5-second undo-toast pattern as single-item remove, per this
  project's established no-confirm-dialogs decision (see memory.md)
- Live-tested in browser: name pre-fill across two sequential adds, Clear all removing
  everything, and Undo restoring the full list

### Phase 3.6 — Favicon
- Generated favicon-32x32.png, favicon-16x16.png, and a properly-sized 180x180
  apple-touch-icon.png from the user-supplied source image (sips, no new deps)
- Added the corresponding `<link>` tags to index.php's `<head>`
- Synced dist/ with the updated index.php and all three favicon files

### Phase 3.7 — Real quantity math (bug found via user testing)
- User caught the app recommending a worse deal (43.00/pack bundle) over a better
  one (79 for 2 cups = 39.50/cup) because the old "Quantity / unit label" field was
  purely a cosmetic text suffix — typing "2" there never divided the price
- Split it into two fields: a real numeric Quantity (defaults to 1, divides Price
  when Promotion = "No promotion") and a separate cosmetic Unit label; Quantity
  auto-disables when any Promotion is selected, since the promotion already defines
  its own unit count (avoids double-counting)
- Fixed a bug caught during live testing: `units()` was updated to read the new
  quantity but `compute()` (the function that actually produces the effective
  price) wasn't, so the price silently never got divided until traced in-browser
- Card display now reads "79.00 for 2" instead of "79.00 · 2" so the quantity's
  effect on price is visible, not just a trailing label
- Live-tested in browser: reproduced the user's exact noodles example end-to-end
  (79 for 2 vs. 129 for 3), confirmed 39.50 now correctly wins Best Value; also
  confirmed Quantity visibly disables/greys out when a promotion is selected

### Phase 3.8 — Tooltip helper text + promo chip detail (requested from user testing)
- Converted the long Price and Quantity helper paragraphs (which were pushing the
  form out of shape) into a small "i" info button next to each label; click to
  toggle a tooltip bubble, click elsewhere or Escape to close, only one open at a
  time. Promotion's helper text stayed as a static one-liner (user's choice — it's
  short and useful to see live while filling bundle fields)
- Promo chips on result cards now spell out the actual deal instead of the generic
  promo name: "[3 for 129.00]" instead of "[Fixed bundle price]", "[2nd item at
  X.XX]" instead of "[Second item at a fixed price]" (bogo/second50/buy3pay2 chips
  unchanged — their labels already fully describe the deal, no hidden params)
- Quantity-based cards (no promotion, Quantity > 1) now get a matching "[Qty N]"
  chip for the same visual treatment as promo-based cards
- Live-tested in browser: tooltip toggle/close-on-outside-click behavior, both new
  chip formats, and re-confirmed the Phase 3.7 39.50-vs-43.00 comparison still
  computes correctly

### Phase 3.9 — Shipping fee field reorder (requested mid-build)
- Moved the "Shipping fee" field in index.php from directly under Price to
  directly under the Promotion fields (after any promo-specific conditional
  fields, before the Add Item button) — markup-order-only change, no JS/CSS
  logic touched
- Synced dist/index.php
- Live-tested in browser: field order with no promotion selected, and with
  "Fixed bundle price" selected (shipping correctly appears after the bundle
  N/X fields, not sandwiched between Promotion and its conditional fields)

### Phase 4a — Unit-price data model rewrite (spec received 2026-09-13)
- Replaced "Quantity" + free-text "Unit label" with structured Unit size
  (number) + Unit of measure (dropdown: ml/l/g/kg/piece/sheet) + Pack count
  (number, default 1) — enables real cross-pack-size comparison (e.g. 850ml×3
  vs 2200ml×1), which the old free-text field couldn't do
- "Price" now always means the pre-promotion price for one listing (Pack count
  units) — clarified in the field's own tooltip, never a total-after-promo or
  already-divided figure
- New `pricePerBaseUnit`, normalized per-100ml/100g (volume/mass families) or
  per-piece/per-sheet, replaces raw effective price for sorting and Best Value
- Items in incompatible unit families (e.g. ml vs piece) are grouped separately
  with a warning banner instead of a forced/misleading Best Value
- Promo chips render as plain language with the resolved price baked in (e.g.
  "Buy 3, pay for 2 → THB155.33/100ml") instead of the old `[Buy 3 Pay for 2]`
  debug-style string
- Pack count disables only for the Fixed bundle promo (its own N/X replace
  Price and Pack count entirely) — all other promo types (BOGO, 2nd item 50%
  off, buy3pay2, 2nd item fixed price) keep Pack count enabled and compose
  with it as an independent multiplier (see memory.md decision)
- Live-tested in browser: the 850ml×3-vs-2200ml×1 core scenario, ml/l and g/kg
  conversion, the classic 79-for-2-vs-129-for-3 noodles regression (still
  correctly picks 39.50 over the bundle's 43.00), BOGO+Pack-count composition
  (180 for a 6-pack BOGO → 15.00/piece), incompatible-unit warning + per-family
  grouping, and the info-tooltip toggles (no `[hidden]`/`display` regression)
- Fixed a real bug found via live testing: the "Unit of measure" `<select>` had
  no `selected` option, so it silently showed "ml" on first page load despite
  the JS intending "piece" as the default (see memory.md)
- Fixed a real bug found via live testing: the results card's "original price"
  line always showed `item.price` even for Fixed bundle items, where `price`
  is completely unused by the actual math — misleadingly implying it was the
  charged price when it wasn't (see memory.md)
- Updated `tests/mobile-overflow-test.html` (it referenced the now-removed
  `item-unit` field) to stress-test a long product name + Fixed bundle promo
  instead of a long free-text unit label — still passes at 375px, 0px overflow

### Phase 4b — Client-side persistence
- Items and the app-wide currency now persist via `localStorage` (key
  `priceCompareState`), saved immediately on every mutation — add, edit,
  remove (storage clears right away; the 5-second Undo toast is a pure
  in-memory splice-back on top), Clear all, and both undo paths
- Per-item validation on load (`isValidItem()`) skips any individual stored
  record that doesn't match the current shape (correct types, known
  `unitOfMeasure`/promo `type`, positive `unitSize`/`packCount`) rather than
  failing the whole load — no old data format exists to migrate since the app
  was session-only before this, this is purely a corruption guard
- Reads and writes both wrapped in try/catch so a `localStorage` throw (quota,
  private-mode restrictions) degrades to in-memory-only for that session
  instead of crashing
- No cross-tab live sync (each tab reads storage on its own load only) — not
  in scope
- Live-tested in browser: item + currency survive a hard refresh, an item
  removal is gone from storage immediately (independent of the Undo toast
  timing), corrupted JSON in storage falls back cleanly to the empty state,
  and a malformed individual record (old field shape) is skipped while a
  valid record alongside it still loads correctly
- Updated the stale top-of-file comment and the header tagline ("this session
  only"), both of which were no longer accurate once persistence landed

### Phase 4d — Unit-of-measure pill selector + plausibility warning (requested from user testing, 2026-09-14)
- product-designer replaced the "Unit of measure" `<select>` with a pill/
  radiogroup selector (Milliliters/Liters/Grams/Kilograms/Piece/Sheet — full
  words, not abbreviations), keyboard-accessible (roving tabindex, arrow/Home/
  End nav), matching the app's dark scanner/price-tag visual system — design
  previewed and confirmed before production files were touched
- Fixed a real bug: the results card's unit display had no space between
  size and unit ("2800l" instead of "2800 l")
- Unit of measure now remembers the last-used selection across adds, same as
  Product name (previously always reset to Piece)
- Added a non-blocking plausibility warning on Unit size for l/ml/kg/g (e.g.
  "Unusually large for Liters — did you mean Milliliters?") after the user
  hit two real magnitude typos (2800 l of detergent, 1000 l of rice) that
  silently won Best Value; doesn't block Add Item, just flags it
- Live-tested in browser: pill styling/keyboard nav, unit memory across adds
  and Cancel, Edit-mode pill highlighting, localStorage reload, 375px mobile
  wrap, and the plausibility warning firing/clearing correctly on both Add
  and Edit

### Phase 4e — Ranked per-product offers view (user loved a reference design, 2026-09-14)
- Full redesign of the results view: offers now group by product name first
  (each distinct product gets its own numbered 01/02/03… ranked block,
  ordered by first-added) instead of one flat Best-Value list
- Added a relative-cost bar per offer (width = thisOffer / mostExpensive) and
  a computed insight sentence per product group ("you'd pay ฿X more per
  litre/kilo/piece with the priciest option here"), scaled ×10 to litre/kilo
  for volume/mass families, unscaled for piece/sheet
- A product with only one offer gets a graceful fallback (no bar, no insight
  banner, no Best Value tag) — just a quiet "add another to see how it
  compares" note
- Offer labels (e.g. "Qty 2", "+ shipping", a promo description) are
  auto-derived from existing fields rather than a new free-text field — user
  chose this over adding a manual "seller name" input
- Form redesigned to a compact Price/Shipping and Size/Pack two-column
  layout with a live "Preview" line showing the computed per-unit price as
  you type (reuses `computeItemPrice()`, no duplicated math); tagline updated
  to "Add every offer you're weighing. It sorts by what you actually pay per
  unit."
- Fixed a real bug found via live testing: the new `productNameOrder`
  tracking array was only ever appended to on Add, never rebuilt from items
  restored via `localStorage` — a hard refresh with existing saved items
  rendered a completely empty results panel (items loaded fine into memory,
  they just never got grouped/rendered). Fixed by seeding the array from
  loaded items on init
- Also fixed a column header that read "PER ML" when the actual numbers were
  per 100ml, and removed ~100 lines of dead code left over from the old
  flat-list card renderer
- Live-tested in browser: multi-offer grouping/sorting, the classic
  79-for-2-vs-129-for-3 regression inside the new layout, single-offer
  fallback, Edit/Remove/Undo, 375px mobile stacking, and localStorage reload

### Phase 4c.pre — innerHTML XSS fix (found during Phase 4c architecture review, 2026-09-15)
- deep-reasoner's Phase 4c architecture review flagged `js/app.js:859`/`:867`
  building the ranked-offers insight banner via `innerHTML` with the raw
  product name — harmless today (self-XSS, you'd have to type it yourself)
  but becomes real XSS once product names can arrive from a scanned photo
  (Phase 4c)
- Fixed by building the headline/sub-line with `textContent`/DOM nodes
  instead of string-concatenated `innerHTML`, matching how the rest of
  `renderResults()` already builds markup
- Synced dist/js/app.js
- Live-tested in browser: a product name containing `<b>Snacks</b> & Co`
  renders as literal visible text in the insight banner, not interpreted as
  markup

### Phase 4c — Photo-assisted entry with free in-browser OCR (2026-11-08)
Azure AI Vision plan dropped at the user's request (no paid AI APIs). OCR now
runs entirely in the shopper's browser with Tesseract.js — no server code, no
API key, no per-scan cost, images never leave the device.
- Built `js/ocr-extract.js`: pure heuristics turning OCR lines into name /
  price / size+unit / pack count, null whenever not confident (31 fixture
  cases in `tests/ocr-extract-test.html`, incl. 2 captured from real
  Tesseract output and adversarial promo/sale-marker cases from QA)
- Fixed a real wrong-value bug found by QA: promo lines like
  "ซื้อ 2 ขวด ลดเพิ่ม 10%" were read as pack count 2; promo lines are now
  skipped for size/pack
- Built the capture UI from the confirmed design: Snap a price tag / Upload a
  screenshot / paste, all 5 states, Tesseract.js v5.1.1 lazy-loaded from
  jsDelivr (pinned + SRI) only on first use, 45s give-up, Cancel/Retake/Remove
- Fill is non-destructive: only empty fields, never the product name if one
  is already there (incl. the remembered name); Remove undoes only the
  photo fills the user hasn't edited
- Added `?v=` asset versioning to index.php (stale cached CSS hid the new
  styles during testing; Cloudflare would do the same for 4h after deploy)
- Live-tested in Chrome with real Tesseract runs: shelf-tag photo (name +
  size filled, price not read), Shopee-style screenshot (name + size +
  unit), typed fields untouched, Remove keeping a typed edit, Cancel mid-scan,
  manual Add after a photo, 375px with no overflow
- Known limitation: Tesseract often can't read very large display digits
  (e.g. a big "59.-" on a shelf tag) and misreads "฿" as "8"/"B", so price
  is frequently left blank for the user to type

### Phase 5 — Visual + UX redesign (light, pro, faster in-store)
- [x] M1: Design direction — UX audit, 3 visual directions, simplified flow, standalone preview (design-plan-phase5.md, design-preview-phase5.html). User picked A "Aisle" (light only), approved all 6 proposed removals; short unit labels kept as designed; no "remember last size/unit" placeholder and no Share action (not requested)
- [x] M2: Built Aisle into index.php / css/style.css / UI layer of js/app.js (math untouched, prices identical on 16 test offers, OCR + overflow tests pass). Also fixed: Clear all → Undo left results blank. Mixed-unit products now show only the incompatible-units note; "vs best" is a currency amount per unit, not %
- [x] M3: Independent QA (375px + 1280px, live) + fixes: edit-rename made offers vanish (blocker), toast blocked sheet toggle, invalid entries now show inline errors (price/size >0, all ≤1e9), ties all marked Best value, reserved product names ("constructor") crash, number spinners hidden, test pages no longer overwrite saved data; new tests/edit-rename-test.html; dist/ synced and re-verified
- [x] Final tech review: verdict ship after fixes, no blockers. Fixed the one data-loss warning (Clear all → add an offer → Undo dropped the new offer); re-verified

### Phase 6 — Barcode scanning (autopilot run, 2026-11-10)
Scan or type a product barcode in the add-offer sheet to fill the product name,
size and unit. The barcode never gives a price.
- [x] M1: Barcode logic + type-the-number entry: new js/barcode.js (check digit, per-barcode memory in the browser, free Open Food Facts lookup), "Scan barcode" chip with a number field, fills Product/Size/Unit and never the price, remembers the barcode when the offer is added. New tests/barcode-test.html (69 checks, ALL PASS). QA found and fixed: a photo taken after a barcode could save the wrong product under that barcode; after Remove, a saved barcode could no longer replace the remembered name
- [x] M2: Camera scanning: "Scan barcode" opens a live camera view read by the browser's built-in barcode reader (Chrome on Android/desktop, no library); a refused camera or a browser without the reader (Safari on iPhone, Firefox) opens the number field with a note. Camera switches off on read, Cancel, sheet close, photo scan, form reset and hidden tab. Camera tests added to tests/barcode-test.html (81 checks, ALL PASS); independent QA passed all 8 checks, old test pages still pass, no overflow at 375px
- [x] M3: dist/ synced (assets at ?v=6a3), all four test pages pass (barcode-test 85 checks), whole-run tech review: ship after fixes, no blockers. Fixed from the review: "Scan again" with a different barcode could save the first product's details under the second barcode; the card now says when an online name was not used; a scan still running can't put its card over the barcode views; the chip hides if js/barcode.js fails to load
- Known limits: iPhone (Safari) has no built-in barcode reader, so it gets the number field only; Open Food Facts is mostly food and may not know many Thai products; not yet tried on a real phone camera
- Not done in this run: README still lacks the barcode feature and the Open Food Facts privacy/CSP note (waits for "mark as completed")

### Phase 7 — Shop-app screenshots read correctly (2026-12-01)
5 real Shopee/Lazada product-page screenshots filled junk names, and both Hi-Q milk pages filled
the free gift's value (฿1,250 / ฿750) as the price.
- [x] M1: Extractor fixes in js/ocr-extract.js (screenshot mode): title = best block of 1-3 wrapped lines with shop-app text, banners and leading [tags] dropped; gift value, instalment, "off with Promo", min-spend and saving lines never give a price; "B" glued to a shop-format amount counts as ฿ (screenshots only); size and pack read from the title only (pack word กล่อง, up to 500). 5 real screenshots added to tests/ocr-extract-test.html (33 cases ALL PASS); QA probes fixed (Extra/Live/Save/Cap in names, B2000 model numbers, banner lines taken as the title)
- [x] M2: Screenshots (upload/paste) are read at up to 3000px in grayscale with extra contrast (js/app.js); camera photos unchanged. End-to-end in the real app: Hi-Q 162 boxes = ฿2,981 / 180 ml / pack 162, Hi-Q 108 boxes = ฿2,199 / 180 ml / pack 108, keyboard = ฿1,686.40, monitor riser and phone = name only (price left blank). 2-4 s per screenshot; old fixtures read the same as before. Assets ?v=7a1, dist/ synced, all test pages pass
- [x] Whole-run tech review: ship after fixes, no blockers. Fixed all 3 warnings: B-as-฿ only in strict shop format ("B2,981", "B387.29"; "Vitamin B12", "B500", "B59" stay blank); Safari ignores ctx.filter, so it gets the same grayscale/contrast done by hand (Chrome keeps the filter, which read the real screenshots best); only "N กล่อง" in a screenshot title may exceed 100 packs, and photos no longer read กล่อง. OCR junk in front of a "[New]" tag is dropped. Tests 37 cases ALL PASS, all 7 images re-checked in the real app, assets ?v=7a3, dist/ synced
- Known limits: Lazada prices whose ฿ is read as "8" ("8387.29") stay blank unless the Buy button price is readable too; not yet tried on a real iPad/iPhone (Safari uses the hand-made grayscale, which left the Hi-Q 108 box price blank in a Chrome simulation)

### Phase 7b — iPhone/iPad read screenshots like the Mac (autopilot run, 2026-12-02)
On the iPhone the Hi-Q 108-box screenshot left the price blank: Safari ignores the canvas grayscale filter, and the hand-made fallback was 1 brightness step off on ~10% of pixels, enough to read "฿2,199" as "82 199".
- [x] M1: The hand-made grayscale now rounds like Chrome (js/app.js grayContrast): 99.99% of 140,864 test colours match, all 7 test images give identical fields on the Chrome and the Safari path through the real app (Hi-Q 108 = ฿2,199 / 180 ml / ×108 on both). Independent QA proved the Safari path really runs. Tests 37 ALL PASS, assets ?v=7b1, dist/ synced. Still to do: re-test on a real iPhone/iPad
- [x] M2 (experiment, nothing shipped): re-reading the Lazada price line enlarged (2-4×), English-only or black/white never turns the leading "8" back into ฿ ("8387.29", "835,990.00") and sometimes changes the digits ("835,930.00"), so it could only add wrong prices. Monitor riser and phone prices stay blank by design
- [x] Whole-run tech review: ship. Added from it: if the hand-made grayscale fails (canvas memory on an older iPhone) the scan reads the colour image instead of failing; the 99.99% Chrome match is noted in the code. Re-checked all 7 images on both paths, assets ?v=7b2, dist/ synced

### Phase 8 — Faster adding, viewer, same product, shop, discount (autopilot run, 2026-12-02)
From the user's iPhone test plus the PO/BA review. User answers: compares both in shops and from screenshots; wants the shop shown if it can be detected; wants vouchers/discounts counted.
- [x] M1: No layout jump and fewer taps. On phones the sheet no longer focuses Price on open (the keyboard popped up, then the screenshot picker closed it and left iPhone Safari's layout shifted); the heading takes focus instead. Re-centring a field only runs while the keyboard is up; the keyboard is put away before a picker opens. New dock button goes straight to the screenshot picker. After adding an offer from a screenshot the sheet stays open with "Added. Next screenshot of …?" (Next screenshot / Undo / Done); typed, photo, barcode and edit adds still close it. "Use a screenshot" is the first chip; the paste hint is hidden on phones. 24-check phone flow test + QA pass (wide screen, edit, Escape, barcode, undo edges), ?v=8a1. Not done: designer's optional "read-only summary instead of the form" (only if the fields still feel annoying). Needs the user's iPhone check
- [x] M2: Tap the photo thumbnail (now a button with a magnifier badge) for a full-screen viewer: fits the width, scrolls, tap to zoom 2× around the tapped spot, Close / Escape / tap outside; a strip at the bottom repeats what was filled ("Price not read" in orange). A blank price after a photo or screenshot outlines the Price box with "Not read from the photo. View photo" — without opening the keyboard. Barcode scans have no photo, so no viewer or hint there. 27-check phone test + QA pass (wide screen 720px cap, camera photo, barcode, edit, inert page behind), ?v=8b1
- [x] M3: Shop: detected from Shopee/Lazada screenshots (js/ocr-extract.js, screenshot mode only), optional Shop box in the renamed "Shop, pack, shipping, promotion" section (with a list of shops used before), shown as a label on each offer row, saved only when set. Under Product: "Same product as …" chips for saved products whose name is (almost) fully inside the new one after sizes/packs/tags are removed (≥90%, core ≥6 letters; measured on real pairs so other brands of the same kind — Dettol vs Lifebuoy, two Thai dish soaps, Milk/Silk — are not offered), and a "Shorter:" chip (brand + product, ≤40 chars). Tested: the two Hi-Q screenshots join one comparison in one tap, both rows labelled Shopee; QA fixed "Pepsi Max" → "Pepsi Ma L", too-loose matching, focus lost after a chip. Extractor tests 40 ALL PASS, 25-check flow test, ?v=8c2
- [x] M4: Optional "− Discount / voucher" in the Shop, pack, shipping, promotion section: money off the whole order (voucher, shop code, coins), taken off after promotion + shipping, before the per-unit price; must be smaller than that total; shown on the row as "(−30 discount)"; old saved offers unchanged. Preview and the discount check share one form-reading helper. Tested: all 6 promotion types × shipping × discount against hand-worked prices (21-check app test; QA 3,000 random combos, 0 mismatches, identical to before without a discount), a discount-only winner ranks first. README updated for Phases 7-8, ?v=8d1
- [x] Whole-run tech review: ship after fixes, no blockers. Fixed: the "Added … Undo" line stayed after closing the sheet, so its Undo could delete an earlier offer during a later edit (now cleared on close and on Edit, and Undo never leaves the form editing a removed offer); Lazada no longer detected from a plain "Recommendations" tab; stored shop trimmed to 40 chars; a stored discount at or above the order total is dropped on load; README notes iOS/iPadOS 15.5+. All flow tests re-run (100 checks), ?v=8d2
- Not done in this run: export/import of offers, Add to Home Screen, several screenshots at once (next candidates from the PO/BA review); the iPhone/iPad check of Phase 8 is the user's

## In Progress

## Pending

## Pending (not yet scheduled — out of scope for this pass per spec)
- User accounts / login
- Cross-store price history over time
