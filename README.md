# sundaejam.kettlekite.com

Site for Sundae Jam, a Kettlekite game. Served by GitHub Pages from `main` (domain in `CNAME`).

- `/` product page, `/support`, `/privacy`, `/terms` (the URLs App Store Connect uses).
- `assets/kk.css`, `game.css`, `game.js`, `kite.svg` and `assets/fonts/` are copied from `kettlekite-site` (`scripts/sync-shared.sh`); edit them there. `assets/theme.css` holds this game's colours.
- `assets/site.css` and `site.js` hold polish on top of the synced files (tap targets, press states, skip link, the hero film resting under reduced motion); they are the same on every game site and are not synced, so fold them into `kettlekite-site` when convenient.
- The game is out (App Store id 6824275538, from November 12, 2026): the hero carries Apple's badge (`assets/app-store-badge.svg`, the same file as kettlekite.com) and every page has the Smart App Banner meta.
- `assets/icon.png` is the app icon (`sundae-sort/unity/Assets/_Project/Art/Icon/AppIcon.png` at 256 px). `assets/media/` holds the page media, all from sundae-sort: `play/` the game's raw captures (`captures/store-raw-1.2.0/iphone-69`, 660 px WebP), `store/` the App Store screenshots (`docs/store/creative/screenshots/iphone-69`, 660 px WebP, in the store's order), `tricks/` crops of the counter in the parlour look (L22, L27, L33, L38, L801), `desserts/` the product renders, `og-parlour.jpg` the 1200x630 social card (built with `art/store/store_creative.py`'s `wide()` from the L198 capture), and the hero recording with its poster.
- Keep `privacy.html`, `support.html` and `terms.html` in step with the App Store privacy details (Data Not Collected) and Google Play's Data safety answers (`sundae-sort` docs/store/android/listing.md); the pages cover both stores. Update them before a version that changes what the game handles ships.
