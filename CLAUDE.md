# A7 II Field Cards (offline phone app)

Kody's Sony A7 II quick-glance settings cards, installed on his Pixel as an app from GitHub Pages (main branch, root).
Also published as a Claude artifact: https://claude.ai/artifact/SXy7uHM9ain5krwfhJzQJ6 (keep both in sync).

## How to update
- All content lives in `index.html` (data arrays near the top of the script: SETUPS, NIGHT_SETUPS, INDOOR_SETUPS, OUTDOOR_SETUPS, ROAD_SETUPS, HIKE_SETUPS, TREE_SETUPS, HUNT_SETUPS, PARK_SETUPS, FISH_SETUPS, DUNE_SETUPS, YARD_SETUPS, WINTER_SETUPS, SKY_SETUPS, FAMILY_SETUPS, TIPS (rendered with tips(title, key)), ISO_ROWS, AP_ROWS, SS_ROWS, MORE_ROWS, SLOTS, PRINTS, CPL_ROWS, LENS_ROWS, SHOTS (shot lists, rendered with shots(title, key) after each setup group), DOF...). Lenses: 50 mm f/1.8 (main) and the 28–70 kit zoom (rarely used).
- `slot: "1"` on a setup card shows a "Saved on dial 1" pill; only mark slots Kody has actually saved (slot 1 = Holiday table, slot 2 = Kids and dogs on the move, as of Nov 2026).
- Setup cards: `ma: true` = Manual + Auto ISO, `m: true` = full Manual, neither = Aperture priority.
- Add to what exists; don't rewrite cards he likes.
- He is not into photographing his truck, builds or gear flat-lays, and has only been to a rodeo once (all removed Nov 2026). The family has no pool, so keep pools out of backyard cards; do not add those back. Every setup section needs a shot list. The A7 II has no "ISO AUTO Min. SS".
- After any change, bump the `CACHE` name in `sw.js` (e.g. field-cards-v3). The app opens from its saved copy first and fetches updates in the background, so he sees a change on the second open with service.
- Fonts are bundled in `fonts/` (no Google Fonts in the app) so nothing external is needed offline. The footer shows "Saved on this phone" when the offline copy exists.
- Each tab is split into views at its `.sec` headings (chips built in JS; SHORT maps long headings to chip labels). Setup tips show one line and notes with lists fold; a chevron shows they open on tap (he likes this compact look). Search box filters every card. Keep new content inside a `sec(...)` section.
- Run `node --check` on the extracted script before pushing.
