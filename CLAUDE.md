# A7 II Field Cards (offline phone app)

Kody's Sony A7 II quick-glance settings cards, installed on his Pixel as an app from GitHub Pages (main branch, root).
Also published as a Claude artifact: https://claude.ai/artifact/SXy7uHM9ain5krwfhJzQJ6 (keep both in sync).

## Tabs (Nov 2026)
- Four tabs: Setups (activity cards), Drills (practice with the 50: Composition, Light, Depth, Motion, Exposure, People, Handling, Review, Challenges), Settings (ISO, Aperture, Sharp zone, What's sharp, Landscape focus, Shutter, Camera, Night — the old ISO, Aperture and Shutter tabs plus the camera settings rows) and More (Light today, Dial slots, Lenses, Polarizer, Printers). Old #iso, #aperture and #shutter links open Settings.
- Builders: setupsHTML, drillsHTML, settingsHTML, moreHTML. Drill data: DRILL_SETUPS (composition), LIGHT_DRILLS, DEPTH_DRILLS, MOTION_DRILLS, EXPO_DRILLS, PEOPLE_DRILLS (setup cards, each with tips and a shot list under keys drill, dlight, ddepth, dmotion, dexpo, dpeople), HANDLING_ROWS, REVIEW_ROWS (row cards).
- Challenges: GAMES (each with rules r, example shot list s and a settings profile p from PROFILES; g groups them; optional at place groups, mo months, c own frame count, k and t clash keys, x extra setting lines, long/lib keep it out of the dealer). `challenges.js` (loaded before the main script, cached by sw.js) holds window.FC_MORE, the unique challenges in a compact format documented at its top; they are added to GAMES with labels #1, #2... Add new unique challenges there, one line each, and keep names unique (ids come from names and Done is stored by id). TWISTS (the old rules and limits plus more) and PLACES are only used when Kody taps Add a twist, or for remixes once every unique challenge for his filter is done.
- Dealer (Drills → Challenges): Pick one for me deals only challenges whose at lists home or yard. Away from home deals only challenges with no at (anywhere) or with town/out, and remixes only with town/out places, so the two buttons do not overlap. Both respect months. The active button is filled. Done, next stores the id in fc-done so it never repeats. Current deal is fc-deal, mode fc-mode. Drills → Library lists every challenge by where (gameCard: Rules with Where/When lines, shot list, settings, twists to try).
- Camera school (Learn my camera): `lessons.js` holds window.FC_UNITS (12 units) and window.FC_LESSONS (124 lessons, format documented at its top; settings codes -, A, S, MA, M, MA1, MA2). The main script turns them into LEARN_GAMES (g "learn", gs = settings shown, unit, num). Kody wants to master the camera and calls this his school: keep lessons in teaching order, add more freely, keep names unique (Done is stored by id from the name). The Learn my camera button deals the first lesson not yet done, in order. Drills, School shows units as tap-to-open groups with done counts and a check on finished lessons. Lessons never get twists or remixes and stay out of the Library.
- Skip for now (learn mode only) moves the current lesson to the back without marking it done; skipped ids live in fc-skip (oldest skip comes back first once every unskipped lesson is done; Done removes it). School marks skipped lessons with ↷.
- More → Progress: Save backup file downloads every fc-* key except fc-wx as field-cards-progress-DATE.json; Restore from file writes them back and reloads. It exists so Kody can clear Chrome data without losing progress; keep any new saved state under an fc- key so backups include it.
- Kody has pre-approved pushing field cards updates to this repo without asking.

## How to update
- All content lives in `index.html` (data arrays near the top of the script: SETUPS, NIGHT_SETUPS, INDOOR_SETUPS, OUTDOOR_SETUPS, ROAD_SETUPS, HIKE_SETUPS, TREE_SETUPS, SHOP_SETUPS, SKI_SETUPS, HUNT_SETUPS, PARK_SETUPS, FISH_SETUPS, DUNE_SETUPS, YARD_SETUPS, WINTER_SETUPS, FALL_SETUPS, CAMP_SETUPS, LAKE_SETUPS, TOWN_SETUPS, GATHER_SETUPS, HOME_SETUPS, FARM_SETUPS, STORM_SETUPS, SHED_SETUPS, PARADE_SETUPS, SKY_SETUPS, FAMILY_SETUPS, TIPS (rendered with tips(title, key)), ISO_ROWS, AP_ROWS, SS_ROWS, MORE_ROWS, SLOTS, PRINTS, CPL_ROWS, LENS_ROWS, SHOTS (shot lists, rendered with shots(title, key) after each setup group), DOF...). Lenses: 50 mm f/1.8 (main) and the 28–70 kit zoom (rarely used).
- `slot: "1"` on a setup card shows a "Saved on dial 1" pill; only mark slots Kody has actually saved (slot 1 = Holiday table, slot 2 = Kids and dogs on the move, as of Nov 2026).
- Setup cards: `ma: true` = Manual + Auto ISO, `m: true` = full Manual, neither = Aperture priority.
- Add to what exists; don't rewrite cards he likes.
- He is not into photographing his truck, builds or gear flat-lays, and has only been to a rodeo once (all removed Nov 2026). The family has no pool, so keep pools out of backyard cards; do not add those back. Every setup section needs a shot list. The A7 II has no "ISO AUTO Min. SS".
- After any change, bump the `CACHE` name in `sw.js` (e.g. field-cards-v3). The app opens from its saved copy first and fetches updates in the background, so he sees a change on the second open with service.
- Fonts are bundled in `fonts/` (no Google Fonts in the app) so nothing external is needed offline. The footer shows "Saved on this phone" when the offline copy exists.
- Each tab is split into views at its `.sec` headings (chips built in JS; SHORT maps long headings to chip labels). Setup tips show one line and notes with lists fold; a chevron shows they open on tap (he likes this compact look). Search box filters every card. Keep new content inside a `sec(...)` section.
- Run `node --check` on the extracted script before pushing.

## Live sky background
- Second `<script>` block (after the main one) draws a canvas sky behind the page. Sun position and all light times (twilight, blue hour, golden hour, sunrise/sunset, dark) are computed on the phone from the clock and location, so they work offline forever.
- Clouds and weather come from Open-Meteo (free, no key; credit is in the footer): 16 days of hourly `cloud_cover` and `weather_code`, saved in localStorage `fc-wx` and refreshed when older than 3 hours and online. Location is saved in `fc-loc` (rounded to 0.01°); falls back to Rexburg.
- Header status line (`#lightnow`) shows the current light and when it ends; tapping it opens More → Light (`.light-card`, today and tomorrow with cloud %).
- In the Claude artifact the CSP blocks geolocation and the weather fetch, so it shows a clear sky at the default location. That's expected.

## App icon
- `icon-source.svg` is the master (golden-hour mountains seen through a lens iris, picked by Kody Nov 2026). `icon-192.png` and `icon-512.png` are rendered from it, scaled to 0.88 so it stays inside the maskable safe zone.
