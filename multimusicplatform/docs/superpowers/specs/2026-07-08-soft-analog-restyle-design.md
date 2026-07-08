# Stave "Soft Analog" Restyle — Design

**Date:** 2026-07-08
**Status:** Approved (direction and layout picked by Matej; see decision log below)
**Mockups:** <https://claude.ai/code/artifact/03ecc31a-c6c9-402d-8805-25eb4340b243> (Variant 1 chosen)

## Goal

Modernize the Stave UI so it stops feeling "blocky" while keeping the analog cassette
identity (warm palette, grain, spools, VU meter, serif display type). Presentation-layer
pass only — no behavioral or architectural changes beyond removing the `zoom` hack.

## Decision log

| Decision | Choice | Alternatives rejected |
| --- | --- | --- |
| Overall direction | **Soft Analog** — evolve current look, single theme | Theme-system-first; full modern-streaming rebrand |
| Layout shell | **Variant 1: keep 3-pane topology, floating rounded panes** | Bottom deck bar; icon rail; deck-first hero; hybrid |
| Sequencing | **PR #34 (library Edit/Refresh fix) is tested by Matej and merged first**; restyle branches off main after | Building restyle on top of the open PR branch |

## What feels blocky today (diagnosis)

1. Zero border-radius anywhere (≈7 rounded elements in the whole app).
2. Hard 1px `border-warm` seams do all separation — no elevation system.
3. Rigid flush 3-pane layout (280px / fluid / 390px) with full-height border seams.
4. Flat fills — no gradients, blur, or layered depth.
5. 9–11px uppercase micro-labels with heavy tracking everywhere.
6. `html { zoom: 1.2 }` hack scales the whole UI and makes click-position math fragile.

## Design

### 1. Foundation (`globals.css`, `tailwind.config.js`)

- New CSS-var tokens (future themes can override them):
  - `--radius-pane: 18px` (the three floating columns)
  - `--radius-card: 12px` (cards, cassette deck, modals, track rows)
  - `--radius-el: 8px` (album art, thumbnails, emoji covers)
  - `--shadow-pane`, `--shadow-card` (soft, dark, warm-tinted)
- Buttons and inputs become pill-shaped (`rounded-full`).
- **Remove `html { zoom: 1.2 }`.** Compensate in the type scale: body stays 16px,
  9px micro-labels become 10–11px with slightly relaxed tracking, key paddings bump
  one Tailwind step. Progress/volume click math (`getBoundingClientRect`) becomes
  reliable as a side effect.
- Unchanged: palette hues, fonts (DM Serif Display / Barlow / Barlow Condensed),
  film-grain overlay, warm radial glows.

### 2. App shell (`AppLayout.tsx`)

- Dark base (`--bg`) shows through as a frame: `p-3 gap-3` around three floating panes.
- Each pane: `rounded-[var(--radius-pane)]`, `--shadow-pane`, hard border seams deleted;
  a 1px light inset top highlight keeps the "machined panel" feel.
- Width rebalance (content width stays ≈ today's): sidebar 280 → 264px, player 390 → 356px.

### 3. Components

- **LeftSidebar:** active nav item = soft rounded amber fill (left border stripe removed);
  playlist rows and emoji covers rounded.
- **UnifiedMusicPlayer:** cassette card `--radius-card`; play button becomes circular
  amber with soft glow shadow; spools, tape-bridge progress, counters, REC dot, VU meter
  stay (VU bars get 2px rounded tops); album art `--radius-el`; volume bar rounded ends.
- **TrackList:** per-row `border-b` deleted; rows are `--radius-card` hover/current fills
  with slightly more padding; current track keeps amber tint, loses left border stripe;
  thumbnails `--radius-el`.
- **Search page:** search input and platform filter become pills; result containers lose outlines.
- **Overlays (ContextMenu, CreatePlaylistModal, PlaylistEditSidebar, Toast):** rounded,
  shadowed; `backdrop-blur` behind modals (the single "glass" touch).
- **Landing / dashboard / profile / library:** same tokens applied — rounded provider
  buttons and platform cards, borders swapped for elevation. Serif hero unchanged.
- **Motion:** 150ms ease transitions on hover fills; existing spool/VU/blink animations unchanged.

### 4. Explicitly unchanged

Topology (3-pane), palette, fonts, grain, all contexts, player adapters, queue logic,
API layer. No new dependencies.

### 5. Deferred (enabled by this design, not built now)

- Theme system (semantic token rename + `data-theme` switching).
- Swappable player skins (engine/skin split of UnifiedMusicPlayer).
- Full-screen Now Playing view.

### 6. Cleanup rolled in

`src/CLAUDE.md` theming section still documents pre-newui tokens (`bg-base`,
`bg-surface`, `text-primary`) — correct it to the real token set as part of this work.

## Process requirements (from Matej)

1. The implementation plan starts with a **function & wiring inventory**: map every
   function/handler in the files to be touched, how they're linked (props, contexts,
   imports), and produce a **testing plan** from that map before any restyle commit.
2. **Baseline gate:** Matej manually tests PR #34 and verifies all functionality works
   *before* restyle work starts. PR #34 merges to main; restyle branches from that.
3. **Post-change verification:** after the restyle, re-check all services and functions
   against the same checklist (documented in the plan) and record results.

## Verification

`npm run lint` + `npm run build` after every work package; full manual pass over the
five pages (landing, dashboard, search, library, profile) with backend + OAuth'd
accounts at the end, with special attention to progress/volume click accuracy after
zoom removal and any layout that silently depended on the 1.2 scale.
