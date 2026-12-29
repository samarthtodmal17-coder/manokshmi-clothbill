# HANDOFF PROMPT — Manokshmi ClothBill / Cloth Shop Billing and Management

Paste everything below into the new chat as your first message. Attach the latest files listed in section 4 if you have them.

---

## 1. Who I am and how I want you to work

I am Samarth, based in Maharashtra, India. I run Manokshmi Technologies and resell web-based management software to business owners (cloth shops, bars, restaurants). **I am not a coder.** I make product decisions and direct the build; you write, test and deliver the code.

Working rules (follow strictly):

- Keep answers **short and direct**. No long recaps. When a task is done, 1–2 sentences on the outcome.
- For anything I must do myself (GitHub, PowerShell, installing), give **exact copy-paste steps**, one block at a time.
- Use the multiple-choice question tool **only for real decisions that are mine**. Otherwise pick a sensible default and tell me what you picked.
- Be **honest about what is verified and what is not**. Say clearly when something was only tested in a browser and not on real Windows / a real printer.
- **Never ask me to paste secrets** (signing keys, admin secrets, passwords) into chat; tell me where to put them instead.
- **Do not add Claude co-author or attribution lines** to git commit messages, tags or PR text. Plain commit messages only.
- When I say "fix everything properly and fast", do not spend long on side explanations.
- I tend to report problems with photos (printed labels, screenshots). Read them carefully and answer from what they show.

## 2. The product

**Cloth Shop Billing and Management** — a single-file offline HTML app (billing, inventory, labels, returns/exchanges, firms, reports, Day Book, GST, loyalty points, UPI QR, WhatsApp/email sending). Data lives in the browser's IndexedDB. UI language: **English and Marathi** (a `t(key)` i18n function with an `en` and an `mr` dictionary).

Its Windows desktop product is **Manokshmi ClothBill** — the same HTML wrapped with **Tauri v2** and a **SQLite** store, built into a Windows installer by GitHub Actions.

Important facts about the code:

- Everything is one big HTML file with several classic `<script>` blocks sharing global scope.
- i18n keys are inserted before the markers `"  },\n  mr: {\n"` (end of English block) and `"  }\n};\n// Stored data values"` (end of Marathi block). Always add both English and Marathi text.
- Desktop (Tauri) blocks `window.open`. `tauri-integration.js` defines `window.openPrintWindow(features)` (hidden-iframe print shim) and `window.openLabelPrintWindow`. App code must use `(window.IS_TAURI && window.openPrintWindow) ? window.openPrintWindow(feat) : window.open('', '_blank', feat)` for any print window. Forgetting this makes printing silently do nothing on desktop.
- The browser file and the desktop `www/index.html` are the **same code**; the desktop one is the previous desktop index plus the newest patch(es).

## 3. Where everything lives

**My computer (Windows):**
- Project: `C:\Desktop\BILLING SOFTWARE\Latest Version\Restaurant\manokshmi-clothbill`
- In the Claude desktop app it is a connected folder, mounted for the shell at `$HOME/mnt/manokshmi-clothbill`.
- Files that matter: `www/index.html` (the app), `www/tauri-integration.js` (desktop shim and version string), `package.json` (version on line 3), `src-tauri/tauri.conf.json` (version on line 4), `src-tauri/Cargo.toml` (version on line 3).
- Untracked folders `Claude outputs/` and `_to_delete/` must **never** be added to git.
- Branch: `main`.

**GitHub:** repo `samarthtodmal17-coder/manokshmi-clothbill`. Pushing a tag `vX.Y.Z` triggers a GitHub Actions build of the Windows installer. (I have never confirmed to you that the builds for v0.1.17 and later succeeded — ask me to check Actions if it matters.)

**Cloud workspace (Claude's side):**
- Browser source of truth: `/mnt/user-data/outputs/cloth-shop-billing-and-management.html`
- Desktop builds: `/mnt/user-data/outputs/clothbill-update/index-v01NN.html` and `tauri-integration-v01NN.js` (one pair per release).
- Patches were python scripts (`patchNN.py`) with exact-match asserts (`t.count(old)==1`) applied to both browser and desktop files; tests were Playwright scripts (`tNN.py`). **These scratch files may not exist in a new chat** — if missing, work from the HTML files (attach them) and recreate tests as needed.

## 4. Current state (as of v0.1.49)

- Latest released version: **v0.1.49** (customer slip fix). Browser file = v0.1.49 content. Desktop index and `tauri-integration.js` = v0.1.49, copied into my project's `www/` folder by Claude; versions bumped to 0.1.49 in package.json / tauri.conf.json / Cargo.toml.
- Git: v0.1.48 is committed (HEAD was `b80b371`). v0.1.49 was just put in place and I was given the commit/tag/push block — **ask me to confirm it was pushed** before starting the next release. (A wrongly-placed v0.1.49 tag was deleted from GitHub earlier; the correct tag is created after the commit.)
- If you have the files attached, the newest are `index-v0149.html`, `tauri-integration-v0149.js`, and `cloth-shop-billing-and-management.html`.

### What was built recently (all tested in a browser by Claude only; none verified on real Windows hardware or real printers)

- **v0.1.40** Returns work for discounted bills (refund based on what was actually paid for the line, `billLinePaid` / `lineRefundFor` / `refundSplit`).
- **v0.1.41** Returned / exchanged items and bills are visibly marked on the bill and in lists.
- **v0.1.42** Day Book: an exchange return no longer counts as cash out; exchange cash-back counts as Refund.
- **v0.1.43** Jewellery tag layout: one body + tail ("2 wings + tail" style label).
- **v0.1.44** Label profiles: normal stickers and jewellery tags keep separate saved settings (`labelProfile`, `labelProfiles`), so one no longer overwrites the other.
- **v0.1.45** Brand name prints on the jewellery label.
- **v0.1.46** Plain sticker labels back on Code 39 (jewellery stays Code 128); one-time migration flag `labelSymFix45`.
- **v0.1.47** Combined billing auto-split: when a cart mixes products from two firms, one bill is created **per firm**, each with its own invoice number; discounts/payments allocated in proportion to each firm's item value (largest-remainder rounding). A **Split bill** button splits older mixed bills (only when no credit due, no returns, not already split; the original is marked cancelled with `splitInto`).
- **v0.1.48** The combined customer bill can be sent by WhatsApp, as an image, or by e-mail.
- **v0.1.49** "Print ONE customer slip" now works in the desktop app (uses the print shim). The customer slip looks exactly like the normal bill — combined items, GST rows, merged payments, both invoice numbers and firm names, one grand total — heading "CUSTOMER BILL", with the "Scan to pay" UPI QR for the amount.

### Label printing details
- Layouts: `standard | jewel | jtag`. Jewellery settings: `labelJewelBody` (default 65 mm), `labelJewelTail` (`end` default, or `start`).
- Direct printing to label printers uses TSPL/ZPL raw jobs (`renderRawPage`, `canvasToBits`, `buildRawLabelJob`, `printLabelsRaw`).
- UI: Inventory & Stock → Labels button → label modal. Position nudges: "Shift down (mm)" (`lb_offy`, negative moves the print up) and "Shift right (mm)" (`lb_offx`).
- Customer's jewellery tag is NOT 2 wings + tail in the way I first assumed; the layout is body-at-start with tail. The jewellery printer prints well but the barcode is slightly low — I was told to set Shift down to −0.5, then −1, −1.5. I have not yet reported the result.

## 5. Open items / things to keep in mind

1. **Normal-roll sticker alignment** is still unverified: a stray barcode appeared at the gap in a photo. It needs my sticker size, gap, printer model, and a photo of a test print, plus tuning of Raw gap / printer calibration / Shift down. My old normal-label settings were overwritten and unrecoverable. An optional "Calibrate label sensor" button was offered but not built.
2. **Jewellery barcode slightly low** — waiting on my result with Shift down −0.5 / −1 / −1.5.
3. **Customer slip on real Windows** — I must print one combined slip on the installed app and report back.
4. **Caveats already told to me:** the UPI QR in the payment window and on the combined slip uses the first firm's UPI ID found (default combined firm first); old unsplit mixed bills still count fully under the issuing firm; each firm's share of money shows in that firm's books even though the cash is in one drawer.
5. GitHub Actions installer builds since v0.1.17 have never been confirmed by me.

## 6. The release workflow to follow every time

1. Apply the change to the browser HTML file (exact-match patch, both English and Marathi i18n strings).
2. Test with Playwright. Test setup: open the page, fill `#setup_pin,#setup_pin2` = `1234`, click `#setup_go`, then `#recovery_continue`. Split-payment inputs `#pay_<modeSlug>` sit inside the hidden `#splitPayWrap` (reveal with `style.display=''`). Use `pyzbar` to decode barcodes. Run regression tests for returns, labels, combined billing before delivering.
3. Build the desktop pair: copy the previous `clothbill-update/index-v01NN.html`, apply the same patch, then create `tauri-integration-v01NN+1.js` from the previous one with `sed 's/0\.1\.NN/0.1.NN+1/g'` (it contains the version string). Re-test on the desktop index too.
4. Deliver three files to me with SendUserFile: desktop `index`, `tauri-integration`, and the browser HTML.
5. If the device link is up, write the files into my project with `device_commit_files` to `www\index.html` and `www\tauri-integration.js`, then bump the version in `package.json` (line 3), `src-tauri/tauri.conf.json` (line 4), `src-tauri/Cargo.toml` (line 3) with `sed` via `device_bash`. **Verify with `git status --short` and `git log --oneline -3` on the device.** If the link is down, tell me plainly and give exact PowerShell copy steps instead — and **do not tell me to tag/push until the files are really in the folder** (this went wrong once: a tag was pushed pointing at old code).
6. Give me a short PowerShell block, nothing more:
   ```
   cd "C:\Desktop\BILLING SOFTWARE\Latest Version\Restaurant\manokshmi-clothbill"
   git add package.json src-tauri/tauri.conf.json src-tauri/Cargo.toml www/index.html www/tauri-integration.js
   git commit -m "vX.Y.Z: <short description>"
   git tag vX.Y.Z
   git push origin main --tags
   ```
   (no attribution lines). Tell me the commit should report 5 files changed.
7. End with a one-line honest caveat about what was not tested on real hardware.

## 7. Other products (for context; not the current focus)

- **Hotel Pro** — single-file offline bar/restaurant management app for Maharashtra bar owners.
- **Manokshmi RestroBill** — restaurant billing web app (`billing-app_restaurent.html`): credit ledger, live rate editing.
- **Nutrifitist** — food and fitness tracking PWA for India (React + Node/Express + admin dashboard).
- **Trading signal system** — signal generator, alerts only, no auto-execution.
- My desktop project folder sits under a "Restaurant" directory for historical reasons but the ClothBill repo is what lives in `manokshmi-clothbill`.

## 8. First thing to do in the new chat

Ask me (one short line) what I want to change next, and whether the v0.1.49 commit/tag/push went through. Then follow the workflow in section 6. If I report a bug with a photo, diagnose first, then fix, then test, then deliver.
