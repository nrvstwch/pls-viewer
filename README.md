# PLS Timing

A small, mobile-friendly web app for visualising **Programmable Limit Switch (PLS)** timing on a press.

**Live app:** https://nrvstwch.github.io/pls-viewer/

## What it does

- PLS entries are organised into **tabs** (groups), e.g. Tooling, Movement, System. Tabs can be added (**+ Tab**), renamed (tap the selected tab), deleted, and **dragged to reorder**. The **Everything** tab is always first and can't be renamed.
- No browser `prompt`/`confirm`/`alert` pop-ups are used (some browsers and embedded views block them); confirmations use the in-page `ask()` dialog.
- Each PLS has a **name, start angle, end angle, colour** and a **visible** toggle. Rows can be added and deleted.
- A circular **dial** shows every visible PLS as an arc on its own concentric ring (outermost = first in the list), so overlapping PLS never hide each other.
- The **Everything** tab shows all groups on one dial, separated by dashed rings.
- A **pointer** (drag the dial, slider, ±1° buttons, or ▶ to sweep) shows which PLS are ON at a given crank angle.
- Data is saved automatically in the browser (`localStorage`). **Export / Import** moves data between devices as a JSON file.

## Angle conventions

- 0° = top dead centre, angles increase **clockwise**.
- If `end < start`, the PLS wraps through 0° (e.g. 300 → 30 is on for 90°).
- `start == end` is zero length; `0 → 360` is always on.

## Code layout

Everything is in a single file, `index.html` — plain HTML/CSS/JavaScript, no build step, no dependencies. Open it in a browser to run it.

Inside the `<script>`:

| Section | Purpose |
|---|---|
| `state` / `sample()` / `load()` / `save()` | Data model: `{ groups: [{ id, name, items: [{ id, name, start, end, visible, color }] }], active, angle }`. `active` is a group id or `'__all__'` for Everything. Stored under localStorage key `pls-timing-v1`. |
| `span()`, `isOn()`, `pt()`, `arcD()` | Angle math and SVG arc path generation. |
| `drawDial()` | Renders the SVG dial (ticks, rings, arcs, pointer, centre read-out). |
| `drawTabs()`, `drawList()`, `rowHTML()` | Render the tab bar and the PLS rows. |
| Event handlers | Delegated listeners on `#tabs`, `#rows`, `#listHead`, plus dial pointer dragging and play/pause. |
| Import / export | JSON download and file upload. |

Typing in a row updates `state` and redraws only the dial (so the input keeps focus); structural changes (add/delete/toggle) redraw the list too.

## Publishing

Hosted with GitHub Pages from the `main` branch (root). Push to `main` and the site updates in about a minute.
