# LCFC Manager

**Lake Champlain Foosball Club** — single-file tournament manager, stats hub, and TV spectator board.

| | |
|---|---|
| **Version** | **7.56** |
| **Build** | December 2, 2026 |
| **Stack** | One `index.html` (HTML + CSS + JavaScript), Tailwind CDN, Chart.js |
| **Storage** | Browser `localStorage` (+ optional GitHub Pages `data/latest.json` for members) |

No build step. Open `index.html` locally or host it on GitHub Pages.

---

## Quick start

1. Download `index.html`.
2. Open it in Chrome / Safari / Edge (or deploy to GitHub Pages).
3. **Export a backup** before replacing a live club file.
4. Operator features (scoring, import/export, recalculate ranking) require **operator mode** (PIN).

### GitHub Pages

- Repo serves `index.html` at the site root (or project path).
- Optional club snapshot: put exported JSON at `data/latest.json` so member visits can load published club data.
- Operator laptop keeps working copy in `localStorage`; members can use the public URL read-only.

---

## Event types

| Type | Color band (TV / UI) | Notes |
|------|----------------------|--------|
| **Singles** | Green | Individual bracket / ranking |
| **Doubles / BYP** | Blue | Pre-set or pick-your-partner teams |
| **DYP** | Yellow | Draw your partner |
| **Monster DYP** | Orange | Ranking rounds → tiered double-elim playoffs |

**Sandbox** events: full play + TV board with sandbox watermark; **excluded** from official stats, awards, and ranking points.

---

## Core tournament features

### Setup
- Create tournament: name, date (editable), type, format, tables (default **3**), race-to (default **5**), best-of series.
- Edit tournament name and date after create.
- Add players from roster (multi-select where available); mark **absent** without wiping career totals.
- Export / import single tournaments or full club backup (operator mode).

### Ranking rounds (Monster / DYP)
- Fair **partner rotation** (prefer new partners; hard avoid consecutive rematch when possible).
- Fair **sit-outs** (no back-to-back sit when alternatives exist; sit ring when field changes).
- High-Low partner draw option (skill strong-with-weak) with fair fallback.
- Tables rotate; on-deck queue; match timers (start after draw / table free).
- Odd field sit logic; with enough tables, keep multiples of 4 playing when possible.

### Playoffs / brackets
- Double elimination trees across event types; byes auto-expanded for 6 / 10 / 14 fields so nobody sits out of the bracket unnecessarily.
- **Monster playoffs**: tiered pairing (top half with bottom half, e.g. 1–6, 2–7…); always **best of 3** once playoffs start.
- Bracket seed for team events used for ranking expected finish (not average of individual RPs alone).
- Score entry, series (Bo3 / Bo5), OT win-by-2 (including scores like 5–7).
- Coin toss / serve side (auto on draw); shown on match cards and TV.
- Delete drawn matches; correct scores with downstream bracket cascade + ranking reapply.

### Multi-event
- Several events live at once; global table occupancy; conflict lock when the same player is needed in two places.
- TV board can show **all active events** or one event.

---

## Club ranking points

- **Start:** 2,000 per discipline.
- **Singles** events → **Singles** points only.
- **Doubles / DYP / Monster** → **Doubles** points only.
- **Combined** = Singles + Doubles (list, profile, Combined tab).
- Points apply on **bracket / playoff** results (not ranking-round only play).
- **Seed adjustment:** ±8 per place vs expected seed/finish.
- **Bonus pool:** ~1% of field RP, locked at playoff create; podium split (toggle 50/30/20 vs 60/30/10 in operator mode).
- Partners on a podium team share equal seed + bonus treatment.
- **Club Ranking “Last week”** column = previous **ISO week** deltas only (not lifetime).
- **Recalculate from events** (operator) rebuilds both disciplines from history.
- Sandbox and import-copy events do not double-count ranking.

Bands (examples): Beginner → Rookie → Amateur → Expert → Pro → Master (skill labels on roster).

---

## Stats & Club DNA

- Career / weekly / by-event-type leaderboards (points, GD tie-break where applicable).
- Podiums, playoff counts, series goals summed **per game**.
- **Teams:** partnership stats (unordered pair, minimum ≥5 matches).
- **Club DNA:** players, matches, goals, champions (titles + unique champions), table load, upset rate, avg match length, avg goals/night, shutouts, geography (player state), etc.
- **Crazy / awards** (examples): Win Machine, Hare, Tortoise, Blitzes, Table Ghost, Giant Killer, Serve Luck, partner duo awards.
- Charts (ranking bars, form, etc.).
- Player profile: ranking, sparkline, rivals, form, DNA / intelligence block, shareable summary.

---

## TV Board

- Full-screen spectator view; optional **Bar mode** + next-up ticker.
- **All events** from home (clean live / on-deck) or single-event with room + standings.
- Match cards: table #, on deck, serve, timer, seeds on playoffs, Live pill, win %.
- **Playoff cards:** red background wash + **event-type left band** (green / blue / yellow / orange) — independent layers.
- Ranking cards: event band only (no red wash).
- Announcer (TV only): chime + speech; Arena style; sound on/off; manual mic on card.
- Auto-refresh (~5s); pause-friendly while scoring.
- Theme follows app theme.

---

## Operator mode

- PIN unlocks scoring, import/export, ranking recalculate, sensitive edits.
- Same PIN toggles off.
- Members without operator mode: read-only banner when viewing published club data.
- Hide import/export when operator is off.

---

## Themes & UI

- Color themes: Pitch, Lake, Tornado, Fog, Sunset, Grape, Night, Midnight, Arena (+ auto).
- Fonts: Inter (default), DM Sans, Plus Jakarta, IBM Plex.
- Mobile-first; home finished events collapsible (name / type / podium, expand for detail).
- Version + last backup / club file stamps on home (compact watermark).
- Footer links: ITSF Rules of Table Soccer and related club docs.

---

## Data model (high level)

- **Players:** name, skill band, optional state, ranking points (singles/doubles/combined), deltas.
- **Tournaments:** type, format, rounds, teams, playoffs, sit-outs, timers, coin toss, ranking deltas, bonus lock, sandbox flag.
- **Persistence:** `localStorage` keys for state + change detection; export JSON backup anytime.

---

## Safeguards

- Sandbox excluded from official aggregation.
- Import-as-copy neutralized for ranking double-apply.
- Bracket score corrections cascade and reapply ranking.
- Fair draw rules degrade gracefully when a perfect matching is impossible (escape hatch).
- Auto-refresh skips while score modal or busy form controls are active.

---

## What's new in v7.56

- Footer ITSF **Standard Matchplay Rules** link updated to [Rules 3.0 PDF](https://rules.tablesoccer.org/ITSF-Standard-Matchplay-Rules-3.0.pdf).
- Footer **Summary of Rule Changes** → [rules.tablesoccer.org/changes](https://rules.tablesoccer.org/changes/).

## Version notes (recent)

| Ver | Highlights |
|-----|------------|
| **7.56** | TV playoff: event-type left band + red background (independent) |
| **7.52** | Playoff red treatment extended beyond Monster-only |
| **7.51** | Separate Singles / Doubles ranking pools + Combined |
| **7.50** | Unified match player attribution for stats |
| **7.49** | Awards podium resolution via team IDs |
| **7.45+** | Teams partnerships section |

After **7.51+**, run **Recalculate from events** once so historical results split correctly by discipline.

---

## Files

| File | Role |
|------|------|
| `index.html` | Entire application |
| `README.md` | This document |
| `data/latest.json` | Optional published club snapshot (hosting) |

---

## Club ops tips

1. Export backup before every app file replace.
2. Use operator mode only on the scoring machine.
3. Cast TV board from a second tab/window; keep score entry on the operator tab.
4. Mark absentees in Monster before playoff draw so sit/partner logic stays fair.
5. Prefer one “source of truth” laptop for writes; members use the published URL.

---

## License / use

Built for **Lake Champlain Foosball Club** weekly play.  
For another club: use a **separate** origin, storage, and `data/latest.json` so rankings never mix.

---

*LCFC Manager v7.56 · ~16.9k lines · single-file web app*
