# LCFC Manager

Tournament and club-ranking manager for the **Lake Champlain Foosball Club**.
The whole app is a single static file: `index.html`.

**Current version:** 7.68 (Dec 16, 2026)

## What it does

- **Events:** Singles, Doubles, DYP and Monster DYP, with single or double elimination playoffs.
- **Players:** a club roster with a Singles and a Doubles ranking for each player.
- **Club ranking:** points are applied from finished events. Singles events feed Singles points, and Doubles / DYP / Monster events feed Doubles points. Both start at 2,000.
- **Bonus pool:** when playoffs are drawn, the pool is locked at 1% of the field's ranking points for the event's discipline (not the combined total). It is split among the top three finishers, 50/30/20 by default or 60/30/10 if you switch the split.
- **Home page:** current event list. **Recent** shows unfinished events plus finished events from the **current calendar month and the previous calendar month** only. Everything older finished goes into a collapsed **Older events** folder, grouped by month/year.
- **Match cards:** split matchup cards; **Enter Score** is a green pill; serve/coin row is a single compact line (Serve · team · H/T · Flip).
- **Extras:** sandbox events, conflict lock for parallel events, spectator/TV view with match announcements, stats, and operator mode for editing.

## Running it

Open `index.html` in a browser, or host it as a static page (for example GitHub Pages). There is no build step.

## Versioning

Update all version stamps in `index.html` on every release: build comment, `lcfc-build` meta, title, `APP_VERSION`, `APP_UPDATED`, `APP_LINES`.

## Changelog

- **7.68** (Dec 16, 2026): Match cards — **Enter Score** is a green pill with white text; coin toss / serve block redesigned as one compact row (no tall H/T stack). Presentation only; flip and scoring logic unchanged.
- **7.67** / **7.66** (Dec 16, 2026): Split team match cards aligned with Enter Score modal colors.
- **7.65** (Dec 8, 2026): Desktop nav **Tournaments** → **Events**.
- **7.64** (Dec 7, 2026): Enter Score modal split team cards.
- **7.63** (Dec 7, 2026): Stats **Monster form** weekly places grid.
