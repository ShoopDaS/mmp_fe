# Soft Analog Restyle Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** De-block the Stave UI — floating rounded panes, elevation instead of border seams, pill controls — per the approved spec `docs/superpowers/specs/2026-07-08-soft-analog-restyle-design.md`, with zero behavioral changes.

**Architecture:** Presentation-layer pass over Next.js 15 / Tailwind components. New shape/elevation CSS-var tokens feed Tailwind utilities (`rounded-pane/card/el`, `shadow-pane/card/glow`); every component's className strings are rewritten to them. The `html { zoom: 1.2 }` hack is removed and compensated by a +1px micro-type map. Two stray legacy style systems (indigo SearchBar/PlatformSelector with dead classes; gradient PlatformCard/ConnectButton) are migrated onto the same tokens.

**Tech Stack:** Next.js 15 (App Router), React 18, TypeScript, Tailwind CSS 3.4 (CSS-var theming). No test framework exists — the test cycle is `npm run lint` + `npm run build` + grep assertions + the manual checklist in Appendix C.

## Global Constraints

- Working branch: `redesign/soft-analog`. Base: `main` **after PR #34 merges** (Task 1).
- NO behavioral changes: no handler, context, adapter, or API-call edits. className/markup-structure edits only (exception: deleting the zoom rule, and Task 2's doc fix).
- Palette hues, fonts, film grain, radial glows, spool/VU/blink animations: unchanged.
- New tokens (defined in Task 3, used everywhere after): `rounded-pane` (18px), `rounded-card` (12px), `rounded-el` (8px), `shadow-pane`, `shadow-card`, `shadow-glow`.
- **Micro-type map** (compensates zoom removal; apply wherever a class string is being rewritten anyway): `text-[9px]`→`text-[10px]`, `text-[10px]`→`text-[11px]`, `text-[11px]`→`text-[12px]`, `text-[12px]`→`text-[13px]`, `text-[13px]`→`text-[14px]`, `text-xs`→`text-[13px]`. Sizes ≥14px unchanged. `tracking-[0.2em]` and `tracking-[0.22em]` → `tracking-[0.18em]`; other tracking values unchanged.
- **Seam rules:** left-accent rows (`border-l-2 border-l-amber`/`border-l-transparent`) → delete the border classes, row gets `rounded-card` (fill alone marks active). Pane-edge seams (`border-r/l border-warm` on aside/player) → delete (elevation replaces). Row separators (`border-b border-warm` per row) → delete. Section separators INSIDE a pane (`border-t/b border-warm` on headers/footers) → keep but demote to `border-t`/`border-b` (default `--border`, 0.10 alpha).
- **Box rules:** cards drop `border border-warm`, gain `rounded-card shadow-card`. Text inputs/textareas KEEP `border border-warm focus:border-amber` (focus affordance), gain `rounded-lg`. Small square boxes (covers, emoji buttons) gain `rounded-el`. Icon-only buttons (`w-7 h-7`, `p-1.5`) gain `rounded-full`. Text buttons gain `rounded-full`.
- **Overlay rule:** `bg-[#130d07]/85` → `bg-bg/70 backdrop-blur-sm`.
- Do NOT stage `multimusicplatform/package.json` / `package-lock.json` (stray uncommitted `ccusage` dependency lives there — leave it out of every commit).
- Commit messages: plain, no Co-Authored-By trailer (user rule: never co-author).
- All paths below are relative to `multimusicplatform/`.
- Appendix B lists known pre-existing bugs that are OUT OF SCOPE — do not fix them in this branch.

---

### Task 1: Baseline gate — PR #34 tested by Matej, merged, branch rebased

**Files:** none (process task)

**Interfaces:**

- Consumes: open PR #34 `fix: wire up library Edit and Refresh buttons` (branch `fix/library-edit-refresh-buttons`).
- Produces: `redesign/soft-analog` rebased onto a main that contains PR #34; a filled-in "Baseline" column in Appendix C.

- [ ] **Step 1: Hand Matej the baseline checklist**

Matej runs the app (backend on 8080, `npm run dev`) on branch `fix/library-edit-refresh-buttons` and completes every row of Appendix C's **Baseline** column, with emphasis on section 7 (the PR #34 features: Edit drawer, Refresh behavior per platform). THIS IS A HARD GATE — no restyle commits until he reports all-pass or explicitly accepts the failures.

- [ ] **Step 2: Merge PR #34**

After Matej's pass: he merges PR #34 on GitHub (or asks us to run `gh pr merge 34 --merge`).
Verify: `gh pr view 34 --json state` → Expected: `{"state":"MERGED"}`

- [ ] **Step 3: Rebase the redesign branch**

```bash
git checkout main && git pull origin main
git checkout redesign/soft-analog && git rebase main
```

Expected: clean rebase (this branch only holds docs commits so far).

---

### Task 2: Verify the function & wiring inventory + confirm the testing plan

**Files:**

- Reference: Appendix A (inventory), Appendix C (testing plan) of this document
- Modify: `src/CLAUDE.md` (stale theming section — lines under "Key Conventions")

**Interfaces:**

- Consumes: post-merge main from Task 1.
- Produces: a verified Appendix A that later tasks and the final verification trust; corrected `src/CLAUDE.md` token documentation.

- [ ] **Step 1: Grep-verify the inventory against post-merge code**

Run each and confirm a hit (PR #34 additions marked ◆ in Appendix A):

```bash
cd multimusicplatform
grep -n "reloadActivePlaylistTracks" src/contexts/HubContext.tsx        # ◆ expect present
grep -n "handleEditClick\|PlaylistEditSidebar" src/app/library/page.tsx # ◆ expect wired (import + onClick)
grep -n "togglePlay" src/components/music/UnifiedMusicPlayer.tsx        # expect useImperativeHandle export
grep -n "playFromList\|addToQueue\|playNext\|moveTrack" src/contexts/QueueContext.tsx
grep -n "openMenu" src/contexts/ContextMenuContext.tsx
grep -rn "bg-surface\|text-accent\|bg-accent\|text-text-secondary" src/components/music/SearchBar.tsx src/components/music/PlatformSelector.tsx  # expect hits = dead classes to migrate in Task 8
```

If any expectation fails, STOP and update Appendix A before proceeding; note the delta in the task commit message.

- [ ] **Step 2: Fix the stale theming docs in `src/CLAUDE.md`**

Replace the "CSS theming" bullet under Key Conventions:

```markdown
- **CSS theming:** Use the Tailwind tokens mapped in `tailwind.config.js` — colors `bg`,
  `warm`, `card`, `raised`, `input`, `amber`, `amber-lt`, `amber-dim`, `rust`, `cream`,
  `cream-dim`, `muted`, `sub`, `text`, `spotify`, `youtube`, `soundcloud`; radii
  `rounded-pane` / `rounded-card` / `rounded-el`; shadows `shadow-pane` / `shadow-card` /
  `shadow-glow`. All map to CSS vars in `globals.css`. Don't use raw Tailwind grays or
  hex values for structural backgrounds.
```

- [ ] **Step 3: Build + commit**

```bash
npm run lint && npm run build   # Expected: exit 0, no new warnings
git add src/CLAUDE.md
git commit -m "docs: verify wiring inventory, fix stale theming tokens in src/CLAUDE.md"
```

---

### Task 3: Foundation — shape/elevation tokens + zoom removal

**Files:**

- Modify: `src/app/globals.css` (lines 5–8 zoom rule; `:root` block lines 11–34)
- Modify: `tailwind.config.js` (`theme.extend`)

**Interfaces:**

- Produces: Tailwind utilities `rounded-pane`, `rounded-card`, `rounded-el`, `shadow-pane`, `shadow-card`, `shadow-glow` — consumed by every later task. Exact CSS var names: `--radius-pane`, `--radius-card`, `--radius-el`, `--shadow-pane`, `--shadow-card`, `--shadow-glow`.

- [ ] **Step 1: Edit `globals.css`**

DELETE:

```css
/* Scale entire UI to match browser zoom at 140% */
html {
  zoom: 1.2;
}
```

ADD inside `:root` (after `--soundcloud: #FF6600;`):

```css
  /* Shape & elevation — Soft Analog */
  --radius-pane:  18px;
  --radius-card:  12px;
  --radius-el:    8px;
  --shadow-pane:  0 16px 40px -20px rgba(0,0,0,0.7), inset 0 1px 0 rgba(240,228,204,0.04);
  --shadow-card:  0 8px 24px -14px rgba(0,0,0,0.6);
  --shadow-glow:  0 6px 18px -6px rgba(224,148,58,0.5);
```

- [ ] **Step 2: Edit `tailwind.config.js`** — add to `theme.extend`:

```js
      borderRadius: {
        pane: 'var(--radius-pane)',
        card: 'var(--radius-card)',
        el:   'var(--radius-el)',
      },
      boxShadow: {
        pane: 'var(--shadow-pane)',
        card: 'var(--shadow-card)',
        glow: 'var(--shadow-glow)',
      },
```

- [ ] **Step 3: Verify + commit**

```bash
npm run lint && npm run build            # Expected: exit 0
grep -n "zoom" src/app/globals.css       # Expected: no matches
git add src/app/globals.css tailwind.config.js
git commit -m "style: add shape/elevation tokens, remove html zoom hack"
```

---

### Task 4: App shell — floating panes (`AppLayout.tsx`)

**Files:**

- Modify: `src/components/layout/AppLayout.tsx:27-61`

**Interfaces:**

- Consumes: Task 3 tokens.
- Produces: pane frame that Tasks 5–6 style into. Player pane width `w-[356px]`.

- [ ] **Step 1: Rewrite the shell markup** (JSX inside `return`; logic untouched):

```tsx
  return (
    <div className="bg-bg h-screen flex overflow-hidden p-3 gap-3">

      {/* PANE 1: Left Sidebar — 264px floating */}
      <LeftSidebar />

      {/* PANE 2: Main Content — fluid, scrollable */}
      <main className="flex-1 min-w-0 flex flex-col overflow-hidden bg-warm rounded-pane shadow-pane">
        <div className="flex-1 overflow-y-auto">
          {children}
        </div>
      </main>

      {/* PANE 3: Player Panel — 356px floating */}
      <div className="w-[356px] flex-shrink-0 bg-warm rounded-pane shadow-pane flex flex-col h-full overflow-hidden">
        {/* ...UnifiedMusicPlayer / empty state exactly as before... */}
      </div>

    </div>
  );
```

Exact string swaps: pane 3 wrapper `w-[390px] flex-shrink-0 border-l border-warm bg-warm flex flex-col h-screen` → `w-[356px] flex-shrink-0 bg-warm rounded-pane shadow-pane flex flex-col h-full overflow-hidden`. Root `bg-bg h-screen flex overflow-hidden` → `bg-bg h-screen flex overflow-hidden p-3 gap-3`. `<main>` gains `bg-warm rounded-pane shadow-pane`.

- [ ] **Step 2: Verify + commit**

```bash
npm run lint && npm run build                                  # Expected: exit 0
grep -n "border-l border-warm\|h-screen" src/components/layout/AppLayout.tsx  # Expected: h-screen only on root div
git add src/components/layout/AppLayout.tsx
git commit -m "style: floating pane shell in AppLayout"
```

---

### Task 5: Left sidebar + playlist sections + PlaylistCover

**Files:**

- Modify: `src/components/layout/LeftSidebar.tsx`
- Modify: `src/components/playlists/CustomPlaylistSection.tsx`
- Modify: `src/components/playlists/PlatformPlaylistSection.tsx`
- Modify: `src/components/playlists/PlaylistItem.tsx`
- Modify: `src/components/music/PlaylistCover.tsx`

**Interfaces:** Consumes Task 3 tokens. No prop/handler changes.

- [ ] **Step 1: `LeftSidebar.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| `<aside>` | `w-[280px] flex-shrink-0 border-r border-warm bg-warm flex flex-col h-full` | `w-[264px] flex-shrink-0 bg-warm rounded-pane shadow-pane flex flex-col h-full overflow-hidden` |
| Brand header | `flex items-center gap-3 px-5 py-5 border-b border-warm shrink-0` | `flex items-center gap-3 px-5 py-5 shrink-0` |
| Nav link base | `flex items-center gap-3 px-4 py-3 font-condensed text-xs tracking-widest uppercase transition-colors` | `flex items-center gap-3 px-4 py-3 font-condensed text-[13px] tracking-widest uppercase rounded-card transition-colors` |
| Nav active | `text-amber border-l-2 border-amber bg-amber-dim` | `text-amber bg-amber-dim` |
| Nav inactive | `text-muted hover:text-amber border-l-2 border-transparent` | `text-muted hover:text-amber hover:bg-warm/50` |
| "Your Library" / "Connected Services" h3 | `font-condensed text-[9px] tracking-[0.2em] uppercase text-muted` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted` |
| Footer | `p-4 border-t border-warm shrink-0` | `p-4 border-t shrink-0` |
| Logout button | `w-full px-4 py-2.5 font-condensed text-[10px] tracking-widest uppercase text-muted hover:text-amber transition-colors flex items-center gap-3` | `w-full px-4 py-2.5 font-condensed text-[11px] tracking-widest uppercase text-muted hover:text-amber hover:bg-warm/50 rounded-full transition-colors flex items-center gap-3` |

- [ ] **Step 2: `CustomPlaylistSection.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Section label | `font-condensed text-[9px] tracking-[0.2em] uppercase text-muted` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted` |
| Expanded container | `pb-2 mt-1 space-y-0.5` | `pb-2 mt-1 space-y-0.5 px-2` (gives rounded rows breathing room without margin/width conflicts) |
| Row button (template) | `w-full flex items-center gap-2.5 px-4 py-2.5 text-left transition-colors group border-l-2 ${isActive ? 'border-l-amber bg-amber-dim text-cream' : 'border-l-transparent text-text hover:bg-warm/50'}` | `w-full flex items-center gap-2.5 px-3 py-2.5 text-left rounded-card transition-colors group ${isActive ? 'bg-amber-dim text-cream' : 'text-text hover:bg-warm/50'}` |
| Cover wrapper | `shrink-0 w-8 h-8 overflow-hidden border border-warm bg-raised` | `shrink-0 overflow-hidden rounded-el` |
| Track count | `text-[11px] text-muted mt-0.5` | `text-[12px] text-muted mt-0.5` |
| Delete span | append `rounded-full` to its class list |

- [ ] **Step 3: `PlatformPlaylistSection.tsx` swaps** — section label same 9→10px/0.18em swap as Step 2; count badge + chevron `text-[10px]` → `text-[11px]`; expanded container `pb-2 mt-1 space-y-0.5` → `pb-2 mt-1 space-y-0.5 px-2` (its `PlaylistItem` rows go rounded in Step 4).

- [ ] **Step 4: `PlaylistItem.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Row (template) | `flex items-center gap-2.5 px-4 py-2.5 cursor-pointer border-l-2 transition-colors group ${isActive ? 'border-l-amber bg-amber-dim text-cream' : 'border-l-transparent text-text hover:bg-warm/50'}` | `flex items-center gap-2.5 px-3 py-2.5 cursor-pointer rounded-card transition-colors group ${isActive ? 'bg-amber-dim text-cream' : 'text-text hover:bg-warm/50'}` (parent container gains `px-2` in Step 3) |
| Cover box | `w-8 h-8 flex-shrink-0 bg-raised border border-warm flex items-center justify-center text-sm overflow-hidden` | `w-8 h-8 flex-shrink-0 bg-raised rounded-el flex items-center justify-center text-sm overflow-hidden` |
| Meta line | `text-[11px] text-muted mt-0.5` | `text-[12px] text-muted mt-0.5` |
| Refresh + import buttons | `p-1.5 transition-all ${…}` | `p-1.5 rounded-full transition-all ${…}` (keep conditionals) |
| Import dropdown | `absolute right-0 top-full mt-1 z-50 bg-raised border border-warm w-48 py-1 overflow-hidden` | `absolute right-0 top-full mt-1 z-50 bg-raised rounded-card shadow-card w-48 py-1 overflow-hidden` |
| Dropdown header | `px-3 py-1.5 text-[10px] text-muted uppercase tracking-wider font-semibold border-b border-warm` | `px-3 py-1.5 text-[11px] text-muted uppercase tracking-wider font-semibold border-b` |

- [ ] **Step 5: `PlaylistCover.tsx`** — fix size mismatch + off-token color:
`sizeClasses.sm.container` `w-10 h-10` → `w-8 h-8`; root class `${container} flex-shrink-0 flex items-center justify-center rounded bg-purple-900/50` → `${container} flex-shrink-0 flex items-center justify-center rounded-el bg-raised`.

- [ ] **Step 6: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -rn "border-l-2\|border-l-amber" src/components/playlists src/components/layout/LeftSidebar.tsx  # Expected: no matches
grep -n "purple-900" src/components/music/PlaylistCover.tsx  # Expected: no matches
git add src/components/layout/LeftSidebar.tsx src/components/playlists/CustomPlaylistSection.tsx src/components/playlists/PlatformPlaylistSection.tsx src/components/playlists/PlaylistItem.tsx src/components/music/PlaylistCover.tsx
git commit -m "style: soft-analog sidebar, playlist rows, covers"
```

---

### Task 6: Player pane — UnifiedMusicPlayer + QueueManager

**Files:**

- Modify: `src/components/music/UnifiedMusicPlayer.tsx:326-498` (render only)
- Modify: `src/components/queue/QueueManager.tsx:75-160` (render only)

**Interfaces:** Consumes Task 3 tokens. `togglePlay` ref API and all handlers untouched.

- [ ] **Step 1: `UnifiedMusicPlayer.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Player section wrapper | `flex-shrink-0 p-5 border-b border-warm` | `flex-shrink-0 p-5 border-b` |
| "Now Playing" label | `font-condensed text-[9px] tracking-[0.22em] uppercase text-muted` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted` |
| "Rec" label | `font-condensed text-[9px] tracking-[0.15em] uppercase text-red-400` | `font-condensed text-[10px] tracking-[0.15em] uppercase text-red-400` |
| Cassette card | `bg-card border border-warm p-4 pt-5` | `bg-card rounded-card shadow-card p-4 pt-5 relative overflow-hidden` — and MOVE the accent-stripe `<div className="absolute top-0 …">` INSIDE this div as first child (so the gradient clips to the rounded card) |
| Tape bridge track | `h-[3px] bg-warm cursor-pointer relative` | `h-[3px] bg-warm cursor-pointer relative rounded-full` |
| Bridge fill | `h-full bg-gradient-to-r from-red-800 to-amber relative` | `h-full bg-gradient-to-r from-red-800 to-amber relative rounded-full` |
| Playhead | `absolute right-0 top-1/2 -translate-y-1/2 translate-x-1/2 w-1 h-4 bg-amber shadow-[0_0_6px_rgba(224,148,58,0.5)]` | append `rounded-full` |
| Album art img | `w-16 h-16 mx-auto mb-3 border border-warm object-cover ${error ? 'opacity-50 grayscale' : ''}` | `w-16 h-16 mx-auto mb-3 rounded-el shadow-card object-cover ${error ? 'opacity-50 grayscale' : ''}` |
| Platform badge | `inline-block mt-2 font-condensed text-[9px] tracking-[0.15em] uppercase px-2 py-0.5 border ${…}` | `inline-block mt-2 font-condensed text-[10px] tracking-[0.15em] uppercase px-2.5 py-0.5 rounded-full border ${…}` (keep the per-platform conditional) |
| Play/pause button | `w-12 h-12 flex items-center justify-center transition-all ${error ? 'bg-warm cursor-not-allowed opacity-50' : 'bg-amber text-bg hover:brightness-110'}` | `w-12 h-12 rounded-full flex items-center justify-center transition-all ${error ? 'bg-warm cursor-not-allowed opacity-50' : 'bg-amber text-bg hover:brightness-110 shadow-glow'}` |
| VU bars | `w-1 origin-bottom ${…}` | `w-1 origin-bottom rounded-t-sm ${…}` |
| Volume track | `w-full h-1 bg-warm relative` | `w-full h-1 bg-warm relative rounded-full` |
| Volume fill | `h-full bg-amber` | `h-full bg-amber rounded-full` |
| Volume thumb | `absolute top-1/2 -translate-y-1/2 w-3 h-3 bg-amber opacity-0 group-hover:opacity-100 transition-opacity` | append `rounded-full` |
| Volume % readout | `font-condensed text-[10px] text-muted w-7 text-right` | `font-condensed text-[11px] text-muted w-7 text-right` |
| "Initializing…" text | `text-center text-muted animate-pulse font-condensed text-[11px] tracking-[0.15em] uppercase` | `…text-[12px]…` |

- [ ] **Step 2: `QueueManager.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Header | `flex items-center justify-between px-5 py-3 border-t border-warm` | `flex items-center justify-between px-5 py-3 border-t` |
| Header label | `font-condensed text-[9px] tracking-[0.22em] uppercase text-muted` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted` |
| Current banner | `bg-amber-dim border-l-2 border-l-amber py-2.5 px-5 flex items-center gap-3` | `bg-amber-dim rounded-card mx-2 py-2.5 px-4 flex items-center gap-3` |
| "Playing" tag | `font-condensed text-[9px] tracking-[0.15em] uppercase text-amber` | `font-condensed text-[10px] tracking-[0.15em] uppercase text-amber` |
| Queue row (template) | `group flex items-center gap-3 py-2.5 px-5 cursor-pointer select-none transition-colors ${isDragging ? 'opacity-40' : 'hover:bg-warm/50'} ${isDragOver && !isDragging ? 'bg-warm border-l-2 border-l-amber' : 'border-l-2 border-l-transparent'}` | `group flex items-center gap-3 mx-2 py-2.5 px-4 cursor-pointer select-none rounded-card transition-colors ${isDragging ? 'opacity-40' : 'hover:bg-warm/50'} ${isDragOver && !isDragging ? 'bg-warm ring-1 ring-amber' : ''}` |
| Row text sizes | `text-[13px]`→`text-[14px]`, `text-[12px]`→`text-[13px]` (banner + rows) |
| Kebab + remove buttons | `w-7 h-7 flex items-center justify-center …` | append `rounded-full` to both |

- [ ] **Step 3: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -n "border-l-2" src/components/queue/QueueManager.tsx   # Expected: no matches
git add src/components/music/UnifiedMusicPlayer.tsx src/components/queue/QueueManager.tsx
git commit -m "style: soft-analog cassette player and queue"
```

---

### Task 7: TrackList

**Files:**

- Modify: `src/components/music/TrackList.tsx:112-183` (row render)

**Interfaces:** Consumes Task 3 tokens. Props interface (15 props), drag handlers, removal animation untouched.

- [ ] **Step 1: Row swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Row container base | `flex items-center gap-3 px-3 py-2.5 cursor-pointer border-b border-warm border-l-2 transition-colors group relative` | `flex items-center gap-3 mx-2 my-0.5 px-3 py-2.5 cursor-pointer rounded-card transition-colors group relative` |
| current conditional | `bg-amber-dim border-l-amber` | `bg-amber-dim` |
| else conditional | `border-l-transparent hover:bg-warm/50` | `hover:bg-warm/50` |
| dragover conditional | `ring-1 ring-amber bg-warm/50` | unchanged (now rounds with the row) |
| Index number | `font-condensed text-[11px] text-muted group-hover:hidden` | `font-condensed text-[12px] text-muted group-hover:hidden` |
| Hover ▶ | `hidden group-hover:block text-amber text-[11px]` | `hidden group-hover:block text-amber text-[12px]` |
| Album img | `w-11 h-11 object-cover border border-warm` | `w-11 h-11 object-cover rounded-el` |
| Placeholder | `w-11 h-11 bg-raised border border-warm flex items-center justify-center text-muted` | `w-11 h-11 bg-raised rounded-el flex items-center justify-center text-muted` |
| Pip | `absolute -bottom-0.5 -right-0.5 w-2.5 h-2.5 rounded-full border border-bg ${pipBgClass}` | unchanged (border-bg ring still reads against rounded art) |
| Title | `text-[14px] font-light truncate ${…}` | `text-[15px] font-light truncate ${…}` |
| Subtitle | `text-[12px] text-sub truncate mt-0.5` | `text-[13px] text-sub truncate mt-0.5` |
| Duration | `font-condensed text-[12px] text-muted flex-shrink-0 min-w-[38px] text-right tabular-nums` | `font-condensed text-[13px] text-muted flex-shrink-0 min-w-[40px] text-right tabular-nums` |
| Kebab | `w-7 h-7 flex items-center justify-center text-muted opacity-0 group-hover:opacity-100 hover:text-amber transition-opacity shrink-0` | append `rounded-full hover:bg-warm/60`, change `transition-opacity` → `transition-all` |

- [ ] **Step 2: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -n "border-b border-warm\|border-l-2" src/components/music/TrackList.tsx  # Expected: no matches
git add src/components/music/TrackList.tsx
git commit -m "style: soft-analog track rows"
```

---

### Task 8: Search page + SearchBar/PlatformSelector token migration

**Files:**

- Modify: `src/app/search/page.tsx` (render only)
- Modify: `src/components/music/SearchBar.tsx` (full class rewrite — dead-token fix)
- Modify: `src/components/music/PlatformSelector.tsx` (full class rewrite — dead-token fix)

**Interfaces:** Consumes Task 3 tokens. `onSearch`/`PlatformState` props unchanged. NOTE: SearchBar/PlatformSelector currently use DELETED tokens (`bg-surface`, `bg-accent`, `text-text-secondary`, `bg-surface-hover`, `animate-fade-in-up`) that silently render nothing — every such class MUST be replaced.

- [ ] **Step 1: `search/page.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Search input wrapper | `flex-1 flex items-center bg-card border border-warm border-r-0` | `flex-1 flex items-center bg-card border border-warm rounded-full focus-within:border-amber transition-colors px-2` |
| Search button | `px-5 bg-amber text-bg font-condensed text-xs tracking-widest uppercase font-semibold hover:brightness-110 transition-all disabled:opacity-50` | `px-5 py-2 my-1 mr-1 rounded-full bg-amber text-bg font-condensed text-[13px] tracking-widest uppercase font-semibold hover:brightness-110 transition-all disabled:opacity-50` (button now sits INSIDE the pill wrapper) |
| Platform toggle buttons | `flex items-center gap-2 px-3 py-1.5 border font-condensed text-[10px] tracking-[0.1em] uppercase transition-colors` | `flex items-center gap-2 px-3.5 py-1.5 rounded-full border font-condensed text-[11px] tracking-[0.1em] uppercase transition-colors` (keep on/off conditionals) |
| YouTube warning box | `mb-6 p-4 bg-youtube/5 border border-youtube/20 flex items-start gap-3` | `mb-6 p-4 bg-youtube/5 border border-youtube/20 rounded-card flex items-start gap-3` |
| Skeleton rows | `flex items-center gap-3 px-3 py-2.5 border-b border-warm` | `flex items-center gap-3 px-3 py-2.5` — and each `bg-amber-dim animate-pulse` block gains `rounded-el` |
| Page h1/subtitle | `text-[15px] text-sub mb-9 leading-relaxed` | `text-[16px] text-sub mb-9 leading-relaxed` |

- [ ] **Step 2: `SearchBar.tsx`** — replace the dead-token classes wholesale:

| Element | Old (exact) | New |
| --- | --- | --- |
| Container | `relative flex items-center bg-surface border border-white/10 rounded-full p-1.5 focus-within:ring-2 focus-within:ring-accent/50 focus-within:border-accent/50 transition-all duration-300 shadow-lg` | `relative flex items-center bg-card border border-warm rounded-full p-1.5 focus-within:border-amber transition-all duration-300 shadow-card` |
| Icon wrapper | `pl-4 pr-2 text-text-secondary` | `pl-4 pr-2 text-muted` |
| Input | `flex-1 bg-transparent text-white placeholder-text-secondary/70 focus:outline-none py-3 text-[15px] min-w-0` | `flex-1 bg-transparent text-cream placeholder:text-muted caret-amber focus:outline-none py-3 text-[15px] min-w-0` |
| Divider | `w-[1px] h-6 bg-white/10 mx-1 hidden sm:block` | `w-[1px] h-6 bg-warm mx-1 hidden sm:block` |
| Submit (disabled arm) | `bg-white/5 text-text-secondary cursor-not-allowed` | `bg-warm text-muted cursor-not-allowed` |
| Submit (enabled arm) | `bg-accent hover:bg-indigo-400 text-white shadow-[0_0_15px_rgba(99,102,241,0.4)] hover:shadow-[0_0_20px_rgba(99,102,241,0.6)] hover:scale-[1.02]` | `bg-amber hover:brightness-110 text-bg shadow-glow hover:scale-[1.02]` |

- [ ] **Step 3: `PlatformSelector.tsx`** — same migration:

| Element | Old (exact) | New |
| --- | --- | --- |
| Trigger open arm | `bg-white/10 border-white/20 text-white` | `bg-amber-dim border-warm text-cream` |
| Trigger closed arm | `bg-white/5 border-white/5 text-text-secondary hover:text-white hover:bg-white/10 hover:border-white/10` | `bg-card border-warm text-muted hover:text-cream hover:bg-warm` |
| Dropdown panel | `absolute right-0 top-full mt-3 w-56 bg-surface-hover border border-white/10 rounded-xl shadow-2xl z-50 overflow-hidden py-1 animate-fade-in-up` | `absolute right-0 top-full mt-3 w-56 bg-raised rounded-card shadow-card z-50 overflow-hidden py-1` |
| Dropdown header | `px-3 py-2 text-[10px] text-text-secondary uppercase tracking-wider font-bold border-b border-white/5 mb-1` | `px-3 py-2 text-[11px] text-muted uppercase tracking-wider font-bold border-b mb-1` |
| Row label | `flex items-center gap-3 cursor-pointer hover:bg-white/5 px-2.5 py-2.5 rounded-lg transition-colors group` | `flex items-center gap-3 cursor-pointer hover:bg-warm/50 px-2.5 py-2.5 rounded-lg transition-colors group` |
| Checkbox | `peer appearance-none w-4 h-4 rounded border border-white/20 bg-black/20 checked:bg-accent checked:border-accent transition-all cursor-pointer` | `peer appearance-none w-4 h-4 rounded border border-warm bg-input checked:bg-amber checked:border-amber transition-all cursor-pointer` |
| Check svg | `absolute w-3 h-3 text-white pointer-events-none …` | `absolute w-3 h-3 text-bg pointer-events-none …` |
| Row name (selected arm / else) | `text-white` / `text-text-secondary group-hover:text-white` | `text-cream` / `text-muted group-hover:text-cream` |

- [ ] **Step 4: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -rn "bg-surface\|text-accent\|bg-accent\|text-text-secondary\|text-white\|indigo" src/components/music/SearchBar.tsx src/components/music/PlatformSelector.tsx  # Expected: no matches
git add src/app/search/page.tsx src/components/music/SearchBar.tsx src/components/music/PlatformSelector.tsx
git commit -m "style: soft-analog search page; migrate SearchBar/PlatformSelector off dead tokens"
```

---

### Task 9: Library page

**Files:**

- Modify: `src/app/library/page.tsx` (render only — this file changed in PR #34; re-locate elements by class string, not line number)

**Interfaces:** Consumes Task 3 tokens. `PlaylistHeaderCard` props and the PR #34 Edit/Refresh handlers untouched.

- [ ] **Step 1: Swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Header card root | `bg-warm border-b border-warm p-6` | `bg-card rounded-card shadow-card m-4 p-6` |
| Cover box | `w-20 h-20 flex-shrink-0 flex items-center justify-center bg-raised border border-warm` | `w-20 h-20 flex-shrink-0 flex items-center justify-center bg-raised rounded-el overflow-hidden` |
| TRACKS + platform badges | `font-condensed text-[9px] tracking-[0.2em] uppercase text-muted border border-warm px-2 py-0.5` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted border border-warm rounded-full px-2.5 py-0.5` |
| Play All btn | `bg-amber text-bg font-condensed text-xs tracking-wider uppercase px-4 py-2 hover:opacity-90 transition-opacity` | `bg-amber text-bg font-condensed text-[13px] tracking-wider uppercase px-4 py-2 rounded-full shadow-glow hover:brightness-110 transition-all` |
| Edit btn | `border border-amber text-amber font-condensed text-xs tracking-wider uppercase px-4 py-2 hover:bg-amber/10 transition-colors` | `border border-amber text-amber font-condensed text-[13px] tracking-wider uppercase px-4 py-2 rounded-full hover:bg-amber/10 transition-colors` |
| Refresh btn | `border border-warm text-muted font-condensed text-xs tracking-wider uppercase px-4 py-2 hover:text-cream transition-colors` | `border border-warm text-muted font-condensed text-[13px] tracking-wider uppercase px-4 py-2 rounded-full hover:text-cream transition-colors` (PR #34 added disabled/refreshing state classes — keep them, only append `rounded-full`) |
| Skeleton rows | `flex items-center gap-4 px-4 py-3 border-b border-warm` | `flex items-center gap-4 px-4 py-3` — skeleton blocks gain `rounded-el` |

- [ ] **Step 2: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
git add src/app/library/page.tsx
git commit -m "style: soft-analog library header and skeletons"
```

---

### Task 10: Overlays — ContextMenu, Toast, CreatePlaylistModal, PlaylistEditSidebar

**Files:**

- Modify: `src/components/ui/ContextMenu.tsx`
- Modify: `src/components/ui/Toast.tsx`
- Modify: `src/components/playlists/CreatePlaylistModal.tsx`
- Modify: `src/components/playlists/PlaylistEditSidebar.tsx`

**Interfaces:** Consumes Task 3 tokens. `openMenu` positioning math (220/300 offsets in ContextMenuContext) untouched.

- [ ] **Step 1: `ContextMenu.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Menu panel | `bg-card border border-warm min-w-[210px] shadow-[0_8px_32px_rgba(0,0,0,0.6)]` | `bg-card rounded-card min-w-[210px] shadow-pane overflow-hidden py-1` |
| All action/toggle/item buttons | keep class strings, only bump `text-xs` → `text-[13px]` in each | |
| Check badges | `ml-auto text-amber text-[10px]` | `ml-auto text-amber text-[11px]` |
| Dividers | `h-px bg-warm my-1` | unchanged |
| Submenu containers | `border-t border-warm max-h-44 overflow-y-auto` | `border-t max-h-44 overflow-y-auto` |

- [ ] **Step 2: `Toast.tsx`** — pill it:
`bg-card border border-warm text-amber font-condensed text-xs tracking-[0.1em] px-5 py-2.5 whitespace-nowrap shadow-[0_8px_32px_rgba(0,0,0,0.6)]` → `bg-card text-amber font-condensed text-[13px] tracking-[0.1em] px-5 py-2.5 whitespace-nowrap rounded-full shadow-pane`

- [ ] **Step 3: `CreatePlaylistModal.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Backdrop | `fixed inset-0 z-[500] bg-[#130d07]/85 flex items-center justify-center` | `fixed inset-0 z-[500] bg-bg/70 backdrop-blur-sm flex items-center justify-center` |
| Panel | `relative bg-card border border-warm w-full max-w-[460px] p-8` | `relative bg-card rounded-card shadow-pane w-full max-w-[460px] p-8 overflow-hidden` (accent stripe stays as first child — now clips to radius) |
| Labels (x3) | `font-condensed text-[9px] tracking-[0.2em] uppercase text-muted mb-2 block` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted mb-2 block` |
| Cover preview | `w-16 h-16 flex items-center justify-center bg-raised border border-warm text-4xl` | `w-16 h-16 flex items-center justify-center bg-raised rounded-el text-4xl` |
| Emoji buttons (template) | `w-9 h-9 border bg-raised hover:bg-warm transition-colors flex items-center justify-center cursor-pointer text-xl ${coverImage === emoji ? 'border-amber bg-amber-dim' : 'border-warm'}` | same + `rounded-el` after `w-9 h-9` |
| Name input / textarea | `w-full bg-raised border border-warm text-cream font-sans text-sm p-3 outline-none focus:border-amber transition-colors placeholder:text-muted` (+`resize-none`) | insert `rounded-lg` after `border-warm` (both) |
| Cancel btn | `px-4 py-2.5 border border-warm text-muted font-condensed text-[11px] tracking-widest uppercase hover:text-cream transition-colors` | `px-4 py-2.5 rounded-full border border-warm text-muted font-condensed text-[12px] tracking-widest uppercase hover:text-cream transition-colors` |
| Create btn | `px-4 py-2.5 bg-amber text-bg font-condensed text-[11px] tracking-widest uppercase font-semibold hover:brightness-110 transition-all disabled:opacity-50` | `px-4 py-2.5 rounded-full bg-amber text-bg font-condensed text-[12px] tracking-widest uppercase font-semibold shadow-glow hover:brightness-110 transition-all disabled:opacity-50` |

- [ ] **Step 4: `PlaylistEditSidebar.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Overlay | `fixed inset-0 bg-[#130d07]/85 z-40` | `fixed inset-0 bg-bg/70 backdrop-blur-sm z-40` |
| Drawer aside | `fixed right-0 top-0 h-full w-80 z-50 bg-card border-l border-warm flex flex-col transform transition-transform duration-300 ease-in-out ${…}` | `fixed right-3 top-3 bottom-3 h-auto w-80 z-50 bg-card rounded-pane shadow-pane flex flex-col transform transition-transform duration-300 ease-in-out ${…}` — and the closed arm of the conditional changes `translate-x-full` → `translate-x-[calc(100%+0.75rem)]` (plain `translate-x-full` would leave a 12px sliver visible past the new `right-3` inset) |
| Header | `flex items-center justify-between px-4 py-4 border-b border-warm` | `flex items-center justify-between px-4 py-4 border-b` |
| Labels (x3), cover preview (`w-20 h-20 … border border-warm text-5xl`), emoji buttons, inputs, error box, Cancel/Save buttons | same transformations as CreateModal Step 3 (labels 9→10px/0.18em; preview + emoji `rounded-el`, drop `border border-warm` on preview; inputs +`rounded-lg`; error box +`rounded-card`; buttons +`rounded-full`, text-[11px]→[12px], Save +`shadow-glow`) | |
| Footer | `px-4 py-4 border-t border-warm flex gap-3` | `px-4 py-4 border-t flex gap-3` |

- [ ] **Step 5: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -rn "bg-\[#130d07\]" src/components   # Expected: no matches
git add src/components/ui/ContextMenu.tsx src/components/ui/Toast.tsx src/components/playlists/CreatePlaylistModal.tsx src/components/playlists/PlaylistEditSidebar.tsx
git commit -m "style: soft-analog overlays — menu, toast, modal, edit drawer"
```

---

### Task 11: Landing page + auth components

**Files:**

- Modify: `src/app/page.tsx` (render only)
- Modify: `src/components/auth/LoginSection.tsx`
- Modify: `src/components/auth/ProviderButton.tsx`

**Interfaces:** Consumes Task 3 tokens. OAuth handlers untouched.

- [ ] **Step 1: `page.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Left panel | `flex-1 flex flex-col justify-between p-14 border-r border-warm` | `flex-1 flex flex-col justify-between p-14` (pane split reads via the hero composition; no seam) |
| Eyebrow | `font-condensed text-[11px] tracking-[0.3em] uppercase text-red-400 mb-6 flex items-center gap-2.5` | `font-condensed text-[12px] tracking-[0.3em] uppercase text-red-400 mb-6 flex items-center gap-2.5` |
| Platform chips | `font-condensed text-[10px] tracking-[0.12em] uppercase px-3 py-1.5 border border-warm text-muted` | `font-condensed text-[11px] tracking-[0.12em] uppercase px-3.5 py-1.5 rounded-full border border-warm text-muted` |
| Bottom quote | `font-display italic text-[15px] text-muted leading-relaxed pt-8 border-t border-warm max-w-[360px]` | `font-display italic text-[16px] text-muted leading-relaxed pt-8 border-t max-w-[360px]` |
| Error box | `w-full max-w-[360px] mb-6 bg-red-500/10 border border-red-500/30 text-red-400 px-4 py-3 text-sm` | append `rounded-card` |

- [ ] **Step 2: `LoginSection.tsx`** — error box +`rounded-card`; divider label `text-[10px] tracking-[0.2em]` → `text-[11px] tracking-[0.18em]`; footer `text-[11px]` → `text-[12px]`; subtitle `text-[13px]` → `text-[14px]`.

- [ ] **Step 3: `ProviderButton.tsx`** —
button template: `w-full px-5 py-3.5 mb-3 border border-warm bg-card text-cream font-condensed text-[13px] tracking-[0.08em] hover:bg-raised transition-colors flex items-center gap-3.5` → `w-full px-5 py-3.5 mb-3 rounded-full border border-warm bg-card text-cream font-condensed text-[14px] tracking-[0.08em] hover:bg-raised hover:border-amber/40 transition-colors flex items-center gap-3.5` (keep disabled conditional).
Badges: `font-condensed text-[9px] tracking-[0.1em] uppercase px-1.5 py-0.5 bg-warm text-muted` → `font-condensed text-[10px] tracking-[0.1em] uppercase px-2 py-0.5 rounded-full bg-warm text-muted`; same for the `bg-amber-dim text-amber` Active badge.

- [ ] **Step 4: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
git add src/app/page.tsx src/components/auth/LoginSection.tsx src/components/auth/ProviderButton.tsx
git commit -m "style: soft-analog landing and auth buttons"
```

---

### Task 12: Dashboard + Profile pages, PlatformCard/ConnectButton on-theme

**Files:**

- Modify: `src/app/dashboard/page.tsx` (render only; PR #34 touched this file — locate by class string)
- Modify: `src/app/profile/page.tsx` (render only)
- Modify: `src/components/dashboard/PlatformCard.tsx` (full restyle — off-theme gradient system)
- Modify: `src/components/dashboard/ConnectButton.tsx` (full restyle — off-theme)

**Interfaces:** Consumes Task 3 tokens. `onDisconnect`/`handleConnect` untouched.

- [ ] **Step 1: `dashboard/page.tsx` swaps**

| Element | Old (exact) | New |
| --- | --- | --- |
| Welcome banner | `bg-card border border-warm relative overflow-hidden mb-7 p-7` | `bg-card rounded-card shadow-card relative overflow-hidden mb-7 p-7` |
| Search Music btn | `px-4 py-2.5 bg-amber text-bg font-condensed text-[11px] tracking-widest uppercase font-semibold hover:brightness-110 transition-all` | `px-4 py-2.5 rounded-full bg-amber text-bg font-condensed text-[12px] tracking-widest uppercase font-semibold shadow-glow hover:brightness-110 transition-all` |
| Your Library btn | `px-4 py-2.5 border border-warm text-muted font-condensed text-[11px] tracking-widest uppercase hover:text-cream hover:border-amber/40 transition-colors` | `px-4 py-2.5 rounded-full border border-warm text-muted font-condensed text-[12px] tracking-widest uppercase hover:text-cream hover:border-amber/40 transition-colors` |
| Quick-action cards | `bg-card border border-warm p-5 text-left hover:bg-raised transition-colors group` | `bg-card rounded-card shadow-card p-5 text-left hover:bg-raised transition-colors group` |
| Platform Status heading | `font-condensed text-[9px] tracking-[0.22em] uppercase text-muted mb-4` | `font-condensed text-[10px] tracking-[0.18em] uppercase text-muted mb-4` |
| Status cards (template) | `bg-card border p-4 flex items-center gap-3` + platform-border conditionals | `bg-card rounded-card border p-4 flex items-center gap-3` + conditionals unchanged (colored borders carry state — keep them) |
| Status labels | `font-condensed text-[10px] tracking-widest uppercase` → `text-[11px]`; sub `text-[11px]` → `text-[12px]` |

- [ ] **Step 2: `profile/page.tsx` swaps** — cards `bg-card border border-warm p-6` → `bg-card rounded-card shadow-card p-6` (x3 incl. all-connected box); message box +`rounded-card`; provider rows `flex items-center justify-between p-4 border border-warm` → `… p-4 border rounded-card`; linked badge +`rounded-full`, `text-[9px]`→`text-[10px]`; section h2s `text-[9px] tracking-[0.22em]` → `text-[10px] tracking-[0.18em]` (x4); field labels same (x4); `<hr className="border-warm mb-10" />` → `<hr className="mb-10" />` (Tailwind preflight gives `hr` a 1px top border in the default `--border` color — dropping `border-warm` demotes the seam).

- [ ] **Step 3: `PlatformCard.tsx`** — replace the gradient card with the token system:

```tsx
const platformInfo: Record<string, { name: string; icon: string; textClass: string; borderClass: string }> = {
  spotify:    { name: 'Spotify',    icon: '🎧', textClass: 'text-spotify',    borderClass: 'border-spotify/30' },
  soundcloud: { name: 'SoundCloud', icon: '🔊', textClass: 'text-soundcloud', borderClass: 'border-soundcloud/30' },
  youtube:    { name: 'YouTube',    icon: '▶️', textClass: 'text-youtube',    borderClass: 'border-youtube/30' },
};
// fallback: { name: platform.platform, icon: '🎵', textClass: 'text-muted', borderClass: 'border-warm' }
```

Root: `bg-gradient-to-br ${info.color} rounded-lg p-6 shadow-xl` → `bg-card border ${info.borderClass} rounded-card shadow-card p-6`.
h3 `text-xl font-semibold text-white` → `text-xl font-semibold text-cream`; sub `text-sm text-white/70` → `text-sm text-sub`.
Active badge `px-3 py-1 bg-white/20 text-white text-sm rounded-full` → `px-3 py-1 bg-amber-dim ${info.textClass} font-condensed text-[11px] tracking-widest uppercase rounded-full`.
Divider `mt-4 pt-4 border-t border-white/20` → `mt-4 pt-4 border-t`.
Disconnect `text-sm text-white/80 hover:text-white underline` → `text-sm text-muted hover:text-red-400 underline transition-colors`.

- [ ] **Step 4: `ConnectButton.tsx`** — same migration:
Connected div `bg-white/10 backdrop-blur-sm rounded-lg p-6 border-2 border-green-500` → `bg-card rounded-card shadow-card p-6 border border-green-500/40`; inner text `text-white`→`text-cream`, `text-gray-300`→`text-sub`.
Main button `w-full text-left rounded-lg p-6 transition-all` + `bg-gray-700 cursor-not-allowed`/`${info.color} hover:scale-105 shadow-lg` → `w-full text-left rounded-card p-6 transition-all` + disabled arm `bg-warm text-muted cursor-not-allowed opacity-50` / enabled arm `bg-card border border-warm shadow-card hover:border-amber/40 hover:bg-raised`; `info.color` map values become per-platform text classes (`text-spotify` / `text-soundcloud` / `text-youtube`) applied to the icon span; h3 `text-white`→`text-cream`; desc `text-gray-200`→`text-sub`; footer `text-white/80`→`text-muted`.

- [ ] **Step 5: Verify + commit**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -rn "text-white\|gray-\|green-600\|orange-600\|red-600\|gradient-to-br" src/components/dashboard  # Expected: no matches
git add src/app/dashboard/page.tsx src/app/profile/page.tsx src/components/dashboard/PlatformCard.tsx src/components/dashboard/ConnectButton.tsx
git commit -m "style: soft-analog dashboard/profile; migrate PlatformCard/ConnectButton on-theme"
```

---

### Task 13: Full post-change verification + PR

**Files:** none (process task) — results recorded in the **Post-restyle** column of Appendix C.

- [ ] **Step 1: Static sweep**

```bash
npm run lint && npm run build   # Expected: exit 0
grep -rn "border-l-2\|bg-\[#130d07\]\|bg-surface\|bg-accent\|text-text-secondary\|purple-900" src/  # Expected: no matches
grep -rn "text-\[9px\]" src/     # Expected: no matches
```

- [ ] **Step 2: Full manual pass (Matej + Claude with `npm run dev` + backend)** — complete EVERY row of Appendix C's Post-restyle column. Zoom-removal hotspots first: seek-click accuracy at several positions/window widths, volume click/wheel, context-menu position near right/bottom viewport edges, overall UI scale feel (if too small, the single agreed knob is bumping the micro-type map one more step — do NOT reintroduce `zoom`).

- [ ] **Step 3: Fix-forward** — any checklist failure gets a `fix:` commit on this branch; re-run the affected checklist section.

- [ ] **Step 4: Open the PR**

```bash
git push -u origin redesign/soft-analog
gh pr create --title "Soft Analog restyle: floating panes, rounded tokens, zoom-hack removal" --body "$(cat <<'EOF'
## Summary
- Adds shape/elevation tokens (rounded-pane/card/el, shadow-pane/card/glow) and removes the html zoom hack (micro-type bumped +1px in compensation)
- Floating 3-pane shell; border seams replaced with elevation; pill buttons/inputs; rounded rows/art/overlays with backdrop blur
- Migrates SearchBar/PlatformSelector off dead pre-newui tokens and PlatformCard/ConnectButton off the gradient system onto Stave tokens
- Fixes PlaylistCover size mismatch (w-10 in w-8 box) and off-token purple background; corrects stale theming docs in src/CLAUDE.md

## Testing
- npm run lint / npm run build clean
- Full manual checklist (baseline vs post-restyle) in docs/superpowers/plans/2026-07-08-soft-analog-restyle.md Appendix C
EOF
)"
```

(No co-author trailer anywhere — user rule.)

---

## Appendix A — Function & Wiring Inventory (verified snapshot, pre-PR#34 + ◆ = PR#34 additions)

### Contexts (exact exposed shapes)

| Context | Exposes | Consumed by |
| --- | --- | --- |
| `AuthContext` | `user`, `isLoading`, `isAuthenticated`, `login(sessionToken)`, `logout()`, `refreshUser()` — calls `apiClient.getUserProfile` | page, dashboard, profile, search pages; LeftSidebar (logout); HubContext (isAuthenticated) |
| `QueueContext` | `tracks`, `currentIndex`, `loopMode`, `shuffle`, `sourceLabel`, `playFromList(tracks,startIndex,sourceLabel?)`, `addToQueue(tracks)`, `playNext(track)`, `removeFromQueue(i)`, `moveTrack(from,to)`, `next():bool`, `previous():bool`, `jumpTo(i)`, `cycleLoopMode()`, `setLoopMode(m)`, `toggleShuffle()`, `clearQueue()`, `getCurrentTrack()` | via `useQueue()` hook: AppLayout, UnifiedMusicPlayer, QueueManager, ContextMenu, search page, library page |
| `HubContext` | `spotifyToken/youtubeToken/soundcloudToken`, `loadPlatformTokens()`, `customPlaylists`+setter, `activePlaylist`+setter, `playlistTrackIds`+setter, `requestPlaylistTrackIds(ids)`, `playlistTracks`, `isLoadingPlaylistTracks`, `ownedPlatformPlaylists`, `requestOwnedPlatformPlaylists(platform)`, `platformPlaylistTrackIds`+setter, `addToPlatformPlaylist(track,playlistId)`, `globalPlayToggle`, `triggerTogglePlay()`, `isPlaying`+setter, ◆`reloadActivePlaylistTracks()` — calls `apiClient.{spotify,youtube,soundcloud}Refresh`, `apiClient.getCustomPlaylistTracks`, 12 `platformHelpers.*` fns | AppLayout, LeftSidebar, ContextMenu, search page, library page, dashboard page |
| `ContextMenuContext` | `state{isOpen,x,y,mode,track,onRemoveFromPlaylist?}`, `openMenu(event,mode,track,options?)`, `closeMenu()` — positions via `getBoundingClientRect` with 220/300 edge-flip offsets | ContextMenu (render), TrackList, QueueManager, UnifiedMusicPlayer (openMenu callers) |
| `ToastContext` | `showToast(message)`, `message` (2500ms auto-clear) | Toast (render), ContextMenu (caller) |

### Key component wiring

| Component | Receives | Calls out to |
| --- | --- | --- |
| `AppLayout` | children | queue.getCurrentTrack → `track` prop to player; watches `globalPlayToggle` → `playerRef.togglePlay()`; token per platform from Hub |
| `UnifiedMusicPlayer` | `track`, `token`, `onTrackEnd`, `onPlayerStateChange`, `customPlaylists` | adapter map (Spotify/SoundCloud/YouTube), `queue.*`, `openMenu`; exposes `togglePlay` via ref |
| `TrackList` | 15-prop interface: `tracks`, `onPlay`, `onTogglePlay?`, `currentTrack`, `isPlaying?`, `isCustomPlaylist?`, `onRemoveFromPlaylist?`, `onReorderTracks?`, `mode?` | `openMenu(e, mode, track, {onRemoveFromPlaylist})`; drag reorder → `onReorderTracks` |
| `QueueManager` | (no props) | `useQueue` (jumpTo/removeFromQueue/moveTrack/clearQueue), `openMenu` |
| `LeftSidebar` | (no props) | `apiClient.createCustomPlaylist/getCustomPlaylists/refreshPlaylist/addTrackToCustomPlaylist`, `platformHelpers.fetch*PlaylistTracks` (import flow), ◆`reloadActivePlaylistTracks` on same-playlist refresh |
| `search/page` | — | inline Spotify+YouTube fetch (convention violation, pre-existing), `apiClient.soundcloudSearch`, `queue.playFromList` |
| `library/page` | — | Hub playlistTracks; `apiClient.reorderCustomPlaylistTracks/removeTrackFromCustomPlaylist`; ◆ Edit → PlaylistEditSidebar + `apiClient.updateCustomPlaylist`; ◆ Refresh → `apiClient.refreshPlaylist`/client refetch |
| `profile/page` | — | `apiClient.getUserAuthProviders/getUserPlatforms/disconnectPlatform`; renders PlatformCard + ConnectButton |
| `LoginSection` | (no props) | `apiClient.googleLogin/spotifyLogin` → `window.location.href` |
| `ConnectButton` | `platform`, `connected`, `onConnect?`(dead), `comingSoon?` | `apiClient.{spotify,youtube,soundcloud}Connect` |

## Appendix B — Known pre-existing issues (OUT OF SCOPE — do not fix here)

1. `QueueContext.playFromList` useCallback deps miss `state.shuffle` → possible stale shuffle read.
2. `ToastContext.showToast` doesn't clear prior timeout → rapid second toast can be cleared early.
3. `ContextMenu` `canAddToPlatform = true` hardcoded (stale comment says "search mode only, non-SoundCloud"); `requestOwnedPlatformPlaylists` cast drops `'soundcloud'` though it's passed at runtime.
4. `QueueManager` kebab calls `openMenu(e, 'search', track as any)` — hardcoded mode + `any` cast.
5. `CustomPlaylistSection.handleDelete` swallows API errors silently; uses native `confirm()`.
6. `search/page` fetches Spotify/YouTube inline instead of via `platformHelpers` (CLAUDE.md violation); `PlatformPlaylistSection` same for Spotify playlists.
7. `ConnectButton.onConnect` never invoked; profile always passes `connected={false}`; profile's local `isLoading` unused.
8. Magic number `480` (desc near-limit) duplicated in CreatePlaylistModal + PlaylistEditSidebar instead of deriving from `PLAYLIST_DESC_MAX_LEN`.
9. Stray `ccusage` dependency in `package.json` (uncommitted working-tree change) — decide separately; never stage it here.

## Appendix C — Verification checklist (run twice: Baseline = PR #34 branch before restyle; Post-restyle = after Task 12)

Legend: ☐B = Baseline pass, ☐P = Post-restyle pass. Backend on :8080 + OAuth'd Spotify/YouTube/SoundCloud accounts required.

**1. Build & static** — ☐B ☐P `npm run lint` clean · ☐B ☐P `npm run build` clean · ☐P grep sweeps from Task 13 Step 1 empty · ☐B ☐P no console errors during full pass

**2. Auth & session** — ☐B ☐P Google login round-trip · ☐B ☐P Spotify login round-trip · ☐B ☐P `?error` param shows error box · ☐B ☐P logged-in visit to `/` redirects to dashboard · ☐B ☐P logged-out visit to `/search`,`/library`,`/dashboard`,`/profile` redirects to `/` · ☐B ☐P logout clears session and redirects · ☐B ☐P session survives page reload

**3. Dashboard** — ☐B ☐P OAuth callback params forward to profile · ☐B ☐P platform status cards reflect connected state · ☐B ☐P Search Music / Your Library / quick-action buttons navigate

**4. Search** — ☐B ☐P results from Spotify + YouTube + SoundCloud merge · ☐B ☐P platform toggles include/exclude sources · ☐B ☐P skeletons while searching · ☐B ☐P click result starts playback + queue from results · ☐B ☐P kebab/context menu on result rows works

**5. Playback per platform** — ☐B ☐P Spotify (Premium SDK) plays/pauses/seeks · ☐B ☐P YouTube plays; embed-restricted track shows error + 10s auto-skip countdown → next · ☐B ☐P SoundCloud plays · ☐B ☐P switching platform (S→Y→SC) suspends old adapter, restores cached one · ☐B ☐P track-end auto-advances · ☐B ☐P loop one / loop all / shuffle behave

**6. Player controls (zoom-removal hotspots)** — ☐B ☐P play/pause from player, TrackList row, and queue banner all sync · ☐B ☐P **seek click lands where clicked** (test 25/50/75% at two window widths) · ☐B ☐P **volume click/drag/wheel accurate**; mute toggle restores prior level · ☐B ☐P spool spin + VU animate only while playing; REC blinks · ☐B ☐P prev/next buttons move queue

**7. Playlists (incl. PR #34 features)** — ☐B ☐P create Stave playlist (emoji, name/desc limits enforced) · ☐B ☐P **Edit opens drawer, rename/emoji save updates header immediately, drawer auto-closes on playlist switch** · ☐B ☐P **Refresh: YouTube/SoundCloud backend refresh updates count; Spotify refetches; button disabled while in flight** · ☐B ☐P sidebar refresh of the OPEN playlist reloads its tracks · ☐B ☐P delete playlist (confirm dialog) · ☐B ☐P import platform playlist → Stave (dup tracks skipped, count updates) · ☐B ☐P select playlist → library shows tracks · ☐B ☐P drag-reorder in Stave playlist persists · ☐B ☐P remove track from Stave playlist (row animates out, count updates) · ☐B ☐P add-to-playlist from search/queue/player kebab (dup shows ✓ and is blocked) · ☐B ☐P add to platform playlist (Spotify/YouTube) works

**8. Queue** — ☐B ☐P Up Next lists upcoming only · ☐B ☐P drag-reorder queue · ☐B ☐P remove from queue · ☐B ☐P jump-to-track on click · ☐B ☐P clear queue · ☐B ☐P play-next vs add-to-queue insertion order

**9. Global UI** — ☐B ☐P context menu opens at kebab, **flips correctly near right/bottom viewport edges**, closes on outside click + Escape · ☐B ☐P toasts appear bottom-center and fade · ☐B ☐P create modal + edit drawer open/close (Escape, backdrop) with blur behind (P only for blur)

**10. Visual pass (P only)** — ☐P all five pages at 1280 / 1440 / 1920px: floating panes with gutters, no horizontal scroll, no seam borders · ☐P grain + warm glows still visible · ☐P no clipped text after micro-type bump · ☐P empty states (no playlist selected, empty queue/📼, no results) look intentional · ☐P overall UI scale feels right without zoom (explicit sign-off from Matej)
