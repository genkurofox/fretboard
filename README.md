# Fretboard

A simple fretboard app to help visualize a six-string, standard-tuned guitar. It explores scales and chords in various ways — chord differences, voice leading, the circle of fifths, and more — by showing them side by side and highlighting exactly what they share and where they differ.

The screen is split into three fretboards. The first two are **input**; the last is a **comparison**.

## The three fretboards

- **Fretboard A** and **Fretboard B** — each displays one scale or chord. For each, choose:
  - **Mode** — Scale or Chord (the two inputs stay linked: changing Mode on one switches both).
  - **Root** — the starting note (A–G♯).
  - **Type** — e.g. Major, Natural Minor, the modes, pentatonics, Blues for scales; triads, 7ths, extensions, sus chords for chords.
  - **Display** — label each note with its **name** or its **interval** from the root.

- **Compared** — combines A and B with a set operation and colors every note by where it comes from:
  - **Union** — everything in either board
  - **Intersection** — only the notes they share
  - **A − B** / **B − A** — notes unique to one board
  - **Symmetric difference** — notes in exactly one board (what changed)
  - **Complement** — notes in neither

  Notes only in A take A's color, notes only in B take B's color, and **shared notes are split diagonally** in both colors at once — so you can read held vs. moving voices, common tones, and differences at a glance.

## Templates

A library of ready-made comparisons, grouped by topic:

- **Compare Scales** — popular scales head-to-head (Major, Minor, the pentatonics, Blues, Dorian, Mixolydian), tagged with the genres they're known for.
- **Voice leading** — common chord moves (V7→I, ii→V, deceptive cadences, secondary dominants); shared tones show as the split, moving voices in each chord's color.
- **Compare Chords** — how a single note defines a chord's quality (major↔minor, dom7↔maj7, m7↔m7♭5, …).
- **Scales for Chords** — which scale to solo over a given chord (Cm7→Dorian, C7→Mixolydian, …).
- **Keys & Circle of Fifths** — neighboring keys (one accidental apart), plus relative and parallel relationships.

## Appearance

- **Wood** — the board material: Maple, Rosewood, or Ebony (each with its own strings and frets).
- **Notes** — the color scheme for the note families: Ice v Fire, Blue v Gold, Red v Blue, Mordor v Gandalf, Bulldogs v Yellow Jackets, and Seminoles v Gators.
- **View** — Full width, 80% width, All three at once (fit to the window), or One at a time (focus a single board; navigate with the on-screen arrows or ↑/↓, Esc to exit).

Your Wood, Notes, View, and all panel selections are **remembered between visits**.

## Details

- Real **equal-temperament fret spacing** (each fret ~17.8% closer than the last; the 12th at the midpoint), a bone nut, steel frets, and side-position dots.
- Tuning is standard **E A D G B E** (high E on top), hard-coded.

## Running it

No build step, no dependencies, no server. Open `index.html` directly in a browser:

```
open index.html
```

Everything — markup, styles, and logic — lives in that one self-contained file.

---

Made by **Fox & Son**.
