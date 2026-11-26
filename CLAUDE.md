# A7 II Field Cards (offline phone app)

Kody's Sony A7 II quick-glance settings cards, installed on his Pixel as an app from GitHub Pages (main branch, root).
Also published as a Claude artifact: https://claude.ai/artifact/SXy7uHM9ain5krwfhJzQJ6 (keep both in sync).

## How to update
- All content lives in `index.html` (data arrays near the top of the script: SETUPS, NIGHT_SETUPS, INDOOR_SETUPS, OUTDOOR_SETUPS, ROAD_SETUPS, HIKE_SETUPS, ISO_ROWS, AP_ROWS, SS_ROWS, MORE_ROWS, SLOTS, PRINTS, CPL_ROWS, DOF...).
- Setup cards: `ma: true` = Manual + Auto ISO, `m: true` = full Manual, neither = Aperture priority.
- Add to what exists; don't rewrite cards he likes. The A7 II has no "ISO AUTO Min. SS".
- After any change, bump the `CACHE` name in `sw.js` (any new string) so the installed app picks up the new version next time it opens with service.
- Run `node --check` on the extracted script before pushing.
