# Stories on a Magnet — Circular Keychain Photo Uploader

This is the customer photo upload page for **Stories on a Magnet** custom circular photo keychains. It is a static website meant to be hosted on **GitHub Pages**.

## What customers do
1. Scan the QR code at the farmers market booth and land on the main page with the Stories on a Magnet logo.
2. Tap **Choose Photos** and pick up to 12 photos from their phone.
3. See each photo as a circular keychain preview (automatically center-cropped). They can optionally **Edit** (drag, pinch or slide to zoom, with a circular crop guide), **Delete**, or **+ Add More** photos.
4. Enter **Your Name** and tap **Submit Photos**.
5. Each photo is saved as a circular PNG with transparent corners, at the full resolution of the uploaded photo, and sent to Google Drive through the existing Google Apps Script upload, with the customer's name plus "(Keychains)" so keychain orders are easy to tell apart. The circular files are ready to use as-is.
6. A thank-you screen appears, with **Upload More Photos** so customers can place another order anytime. There is no limit on how many times a customer can submit.

## Files
- `index.html` — the whole app (page, styles, and logic in one file).
- `logo.png` — the Stories on a Magnet logo (512×512, transparent background).

## Hosting on GitHub Pages
Upload `index.html` and `logo.png` to the repository, then turn on GitHub Pages (Settings → Pages → deploy from the main branch, root folder). The page link GitHub gives you is the one to turn into the QR code.
