# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single self-contained HTML file (`index.html`) that renders three interactive guitar-fretboard panels. Fretboard A and Fretboard B each show one scale or chord; the third panel, Compared, combines them with a set operation and colors every note by which board it came from. No build step, no dependencies, no server. `mockup.html` is a local design sketch and is git-ignored.

To preview changes: `open index.html` (macOS). There is no dev server, watch mode, or test suite. For a quick smoke test without a browser window, dump the DOM with headless Chrome and check that each `.panel` contains an `<svg>`.

## Architecture

Everything lives inside one `<script>` block in `index.html`. The flow is:

- **Music data** — lookup tables drive everything:
  - `NOTES` — chromatic pitch classes indexed `A=0 ... G#=11` (sharps only). Helpers `noteIndex(name)` and `display(name)` (replaces `#` with `♯` for UI).
  - `SCALES` / `CHORDS` — name → semitone-offset arrays from root. `DESCRIPTIONS` holds a one-line blurb per type for the side panel.
  - `INTERVALS` — `['R','m2','M2','m3','M3','P4','TT','P5','m6','M6','m7','M7']`, indexed by semitone distance from root, used when a panel's Labels control is set to `Intervals`.
  - `OPERATIONS` / `OP_DESCRIPTIONS` — the six set operations for the Compared panel (union, intersection, A − B, B − A, symmetric difference, complement).
- **Appearance tables** — `WOODS` (Maple / Rosewood / Ebony: board color plus string and fret "ink") and `NOTE_THEMES` (two-pole color families: `aRoot`/`aTones` for Fretboard A, `bRoot`/`bTones` for Fretboard B, `neither` for the complement set). Theme names follow the pattern `X v Y` (e.g. `Ice v Fire`). The default theme is looked up by name, so renaming a theme key means updating the `notesName` fallback too; the fallback also guards against a missing key by taking the first theme.
- **`buildPanel(panelEl, idx, defaults, onModeChange)`** — wires up Fretboard A or B. Holds local state `{ mode, root, type, display }`, builds the Kind / Root / Type / Labels controls, and re-runs `render()` on change. Mode is `Scale` or `Chord` only; the two source panels keep Mode in sync via `onModeChange`. Each render publishes its pitch-class set through `publishPanel()` so the Compared panel can react.
- **`buildOpPanel(panelEl, idx, aIdx, bIdx, defaults)`** — wires up the Compared panel. Subscribes to the two source panels, applies the chosen operation, and renders with per-note source tags so notes in both boards get a diagonal A/B split fill. Intervals and root coloring there are measured against Fretboard A's root.
- **`renderFretboard(highlighted, rootPc, mode, displayMode, sources, family)`** — pure function returning an SVG string: wood, equal-temperament fret spacing, inlays (3/5/7/9/15 single, 12 double), nut, strings (top three plain, bottom three wound), fret numbers, open-string tuning labels, and note dots colored from the active `NOTE_THEMES` entry.
- **Header controls** — View (`full` / `pct80` / `all` / `one`), Wood, Notes, the Templates modal (`PRESETS`, grouped by `cat`, applied by `applyPreset`), and the About modal.
- **Persistence** — every choice is saved to `localStorage` under `SETTINGS_KEY` by a single delegated `change` listener plus explicit `saveSettings()` calls from presets and view changes. `SAVED` is read once at load; unknown or stale values fall back to defaults.

## Conventions to preserve when editing

- **Tuning** is hard-coded `['E','B','G','D','A','E']` (high E first / top of diagram). Adding tunings means changing this array and any UI to pick it; don't generalize prematurely.
- **Fret spacing** is real equal temperament (distance to fret n is proportional to `1 - 2^(-n/12)`, normalized so `NUM_FRETS` fills the board). Keep dot positions derived from the same function.
- **Nut**: fret 0 is drawn as a solid bone-colored `<rect>`, slightly wider than the steel frets, with the strings crossing over it. Keep the nut.
- **Open-position dots** render as a hollow ring just left of the nut so they don't visually merge with the tuning label. Keep that offset in sync with `margin.left` if you change layout.
- **Two-character labels** (`m2`, `M3`, `TT`, …) auto-shrink one font point inside dots so they fit. Preserve this when adding any new label set.
- **Shared notes on the Compared board** use the diagonal split fill; A-only notes use the A family, B-only the B family. Don't introduce a third color for "both".
- Pitch classes use sharps only; there is no enharmonic-aware naming. If a request needs flats (e.g. proper key signatures), that is a real change to `NOTES` plumbing, not a one-line tweak.
- **Bumping `SETTINGS_KEY`** is the way to invalidate saved settings if their shape changes.
