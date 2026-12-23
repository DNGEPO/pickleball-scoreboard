# Pickleball Stacking Scoreboard

A mobile-friendly doubles pickleball side-out scoreboard with an editable court, automatic server/receiver tracking, referee view, undo/redo, local saving, and offline caching.

## Publish on GitHub Pages

1. Create a public GitHub repository named `pickleball-scoreboard`.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to the repository root.
3. Open **Settings > Pages**. Choose **Deploy from a branch**, **main**, **/(root)**, then **Save**.
4. After deployment, visit `https://YOUR-USERNAME.github.io/pickleball-scoreboard/`.
5. On iPhone, open the site in Safari, tap Share > Add to Home Screen.

## Usage

Tap player names directly on the court to edit them. The initial Blue right-court player serves at 0-0-2. Tap the rally winner after each rally. Rotate and switch ends change only the view, not the score. New game resets the score and keeps names. The app saves state locally on the device; offline use works after the site and service worker have loaded successfully.

## Notes

Traditional side-out scoring only, not rally scoring. The court diagram shows official serving/receiving service courts rather than exact physical stacking waiting positions. Data is stored in the browser and does not sync across devices. The site is public; don't include private information in the repository.
