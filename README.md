# LCFC Manager

Tournament and club-ranking manager for the **Lake Champlain Foosball Club**.
The whole app is a single static file: `index.html`.

**Current version:** 7.90 (Dec 30, 2026)

## Downloads

<a href="./index.html" download="index.html">Download index.html</a> · <a href="./README.md" download="README.md">Download README.md</a>

## What it does

- **Events:** Singles, Doubles, DYP and Monster DYP, with single or double elimination playoffs.
- **Event Control Center:** collapsible operations overview with its open/closed preference saved per event.
- **Monster DYP dashboards:** collapsible fairness compares actual sit-outs with attendance-adjusted expectations; draw transparency shows the latest verifiable round's eligible players, sit-outs and pairings. The shared DYP/Monster picker uses a persistent round-robin sit queue that advances only when a round is recorded, protects first-match players when experienced players can fill seats, and avoids recent sits or repeat co-sitters with up to a one-sit debt window when possible. Match generation avoids rematches from the previous round when possible and minimizes completed-opponent history. Incomplete rounds are excluded from fairness calculations; new rounds record their eligible roster.
- **Players:** a club roster with a Singles and a Doubles ranking for each player.
- **Club ranking:** points are applied from finished events. Singles events feed Singles points, and Doubles / DYP / Monster events feed Doubles points. Both start at 2,000.
- **Bonus pool:** when playoffs are drawn, the pool is locked at 1% of the field's ranking points for the event's discipline (not the combined total). It is split among the top three finishers, 50/30/20 by default or 60/30/10 if you switch the split.
- **Home page:** current event list. **Recent** shows unfinished events plus finished events from the **current calendar month and the previous calendar month** only. Everything older finished goes into a collapsed **Older events** folder, grouped by month/year.
- **Match cards:** split matchup cards without redundant Team A / Team B labels across ranking rounds and playoff match views. Team colors match the Enter Score modal (blue for A, amber for B), with serve status, coin-toss controls, win projections, timers and score actions retained.
- **Awards:** career leaders, form/drama, playoff and match-clock awards in the Stats tab. Includes **Serve Luck** (best win rate when serving, 5+ serve matches), **Most Serves** (most matches served, 5+), **Least Serves** (fewest matches served on record), **Most Playing Minutes** and **Least Playing Minutes** (cumulative time in completed timed matches across all events, including sandbox events; at least one timed match), **Shutout Shield** (most shutout wins, 5+ matches), **Consistency** (lowest normalized finish variation across 5+ completed playoffs), and **Playoff Conversion** (best playoff win rate, 5+ matches). **Attendance Rate** compares roster entries with completed-match appearances across finished events with recorded matches (5+ events); this is a participation proxy, not a check-in record. Serve data comes from each match's recorded coin toss.
- **Extras:** sandbox events, conflict lock for parallel events, spectator/TV view with match announcements, stats, and operator mode for editing.

## Running it

Open `index.html` in a browser, or host it as a static page (for example GitHub Pages). There is no build step. Use the links above to download either file.

The page loads these from the internet, so it needs a connection:

- Tailwind CSS (CDN)
- Chart.js 4.4.1 (jsDelivr)
- Google Fonts (Inter, DM Sans)

## Data

- Everything is saved in the browser's `localStorage` (main key: `foosmanager_v1`). Other `lcfc_*` keys hold UI settings such as operator mode, bonus split, folder open/closed state, TV options and per-event Event Control Center / Monster DYP dashboard collapse state.
- Use **Export all** to download a full backup as JSON, and **Import** to load one.
- **Member snapshot:** members can load shared data from `data/latest.json` next to the app. To publish it, export a full backup and upload it as `data/latest.json` (for example in the GitHub Pages repo). The **Reload** button on the home page fetches it.

## Versioning

**Every change gets a version bump.** Update all of the following in `index.html`:

| What | Where |
| --- | --- |
| Build comment (version + date) | line 2 |
| `lcfc-build` meta tag | head |
| Page `<title>` | head |
| Home version watermark fallback | `home-version-watermark` |
| `APP_VERSION` | top of the main script |
| `APP_UPDATED` | line after `APP_VERSION` |
| `APP_LINES` (lines-of-code watermark) | near `APP_VERSION` |

Rules for `APP_LINES`:

- Set it to the file's real line count after all other edits.
- The version also shows on the home page, in the browser tab title and in the page `data-lcfc-build` attribute. These are filled from `APP_VERSION` at load, so a stale value there means the deployed file or the browser cache is old.

## Changelog

- **7.90** (Dec 30, 2026): Seeds sit rotation without alphabetical ordering and advances it only when a round is recorded, protects new players through their first match, avoids recent/repeated sit-outs within a one-sit debt window, and globally minimizes immediate opponent rematches for small even draws (up to 12 teams).
- **7.89** (Dec 30, 2026): Adds a one-sit debt fallback to avoid a third co-sit when a less-repeated option remains after recent-sit preferences, while retaining attendance-adjusted sit-debt priority.
- **7.88** (Dec 30, 2026): Added a per-event collapse button to the Event Control Center; its open/closed state persists across event renders.
- **7.87** (Dec 30, 2026): Added sit-out group rotation as a tie-breaker: among equally due candidates after recent-sit checks, the picker prefers combinations with fewer prior co-sits.
- **7.86** (Dec 17, 2026): Changed DYP/Monster ranking-round sit selection to attendance-adjusted expected-minus-actual sit debt, added eligible-player snapshots to new rounds, and retained first-match newcomer protection with recent-sit tie-breaks.
- **7.85** (Dec 17, 2026): Added independently collapsible Monster DYP fairness and draw-transparency dashboards to event details. Attendance-adjusted sit expectations exclude incomplete rounds; draw transparency shows saved eligible players, sit-outs and matchups while disclosing that seeds and operator-change history are not recorded.
- **7.84** (Dec 17, 2026): Fixed an awards-list syntax error that prevented the app script from starting and loading the club backup.
- **7.83** (Dec 17, 2026): Restored GitHub Pages project-path normalization so slashless project URLs fetch `data/latest.json` from within the repository path.
- **7.82** (Dec 17, 2026): Reverted the v7.80 slashless GitHub Pages snapshot URL normalization and restored relative URL resolution.
- **7.81** (Dec 17, 2026): Added Most/Least Playing Minutes Awards, aggregating completed timed matches across all events, including sandbox events.
- **7.80** (Dec 16, 2026): Normalized snapshot URL resolution for slashless GitHub Pages project URLs so `data/latest.json` stays under the deployed project path.
- **7.79** (Dec 16, 2026): Replaced the Player DNA radar/index with an evidence-based scout report and scoreline-margin breakdown, retained the archetype, and surfaced raw match measures with sample sizes.
- **7.78** (Dec 16, 2026): Reworked the player profile into one scrollable dashboard with quick-jump controls, and made Season stats year-specific using official completed matches, event date with creation-date fallback, and 3 points per win.
- **7.77** (Dec 16, 2026): Applied event-step rendering to both the profile rank chart and the exported player card, removing the remaining smooth-line renderer.
- **7.76** (Dec 16, 2026): Changed the player profile's rank-over-time sparkline to a step chart that shows rating changes at event checkpoints.
- **7.75** (Dec 16, 2026): Added Stats → Awards for Shutout Shield, Consistency, Playoff Conversion and Attendance Rate, with minimum sample requirements and documented participation-proxy semantics.
- **7.74** (Dec 16, 2026): Constrained the event date input and centered it within its card, including centered date text.
- **7.73** (Dec 16, 2026): Fixed the event date field sizing/alignment and removed the solid blue fill from TV Board while retaining its accent text and action.
- **7.72** (Dec 16, 2026): Redesigned the tournament event header with clearer title/metadata hierarchy, grouped editable settings, and a more prominent TV Board action. Preserved all existing event controls and handlers.
- **7.71** (Dec 16, 2026): Removed the app home-page download links for `index.html` and `README.md`; the README download links remain available here. Updated build/version metadata and line-count watermark.
- **7.70** (Dec 16, 2026): Made `index.html` and `README.md` explicit download links in the app and README, using the browser download attribute.
- **7.69** (Dec 16, 2026): Added separate home-page download buttons for `index.html` and `README.md`. Updated build/version metadata and line-count watermark.
- **7.68** (Dec 16, 2026): Two new Awards in Stats → Awards — **Most Serves** (most matches served, 5+ serve sample) and **Least Serves** (fewest matches served on record). Both read the serve side already recorded by each completed match's coin toss, next to the existing Serve Luck award. Presentation-only: no ranking, bonus pool or history changes. Version/line-count bump.
- **7.66** (Dec 16, 2026): Refreshed ranking-round and playoff match cards with a split Team A / Team B layout. Team colors match the split Enter Score modal; serving-team indicators and existing coin-toss, score, timer, projection and match actions are retained. Presentation-only update.
- **7.65** (Dec 8, 2026): Build/version update.
- **7.64** (Dec 7, 2026): Enter Score modal redesigned with split team cards.
- **7.63** (Dec 7, 2026): Stats tab **Monster form** — full-club grid of ranking-round places by Monster night (avg place, nights played).
- **7.63** (Dec 4, 2026): **DYP playoffs** use **random (fair) partners**; **Monster DYP** playoffs stay **tiered by ranking standings**.
- **7.61** (Dec 4, 2026): Home **Recent** events limited to the **current and previous calendar month**; all older finished events stay under **Older events**.
- **7.59** (Dec 4, 2026): Home page groups finished events older than 2 months into an "Older events" folder with month/year sub-folders.
