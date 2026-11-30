# PLS Timing

A small, mobile-friendly web app for visualising **Programmable Limit Switch (PLS)** timing on a press.

**Live app:** https://nrvstwch.github.io/pls-viewer/

## What it does

- PLS entries are organised into **tabs** (groups), e.g. Tooling, Movement, System. Tabs can be added (**+ Tab**), renamed (tap the selected tab), deleted, and **dragged to reorder**. The **Everything** tab is always first and can't be renamed.
- No browser `prompt`/`confirm`/`alert` pop-ups are used (some browsers and embedded views block them); confirmations use the in-page `ask()` dialog.
- Each PLS has a **name, start angle, end angle, colour** and a **visible** toggle. Rows can be added, deleted, and reordered by dragging the ⋮⋮ grip (within their own tab); ring order on the dial follows list order.
- A circular **dial** shows every visible PLS as an arc on its own concentric ring (outermost = first in the list), so overlapping PLS never hide each other.
- The **Everything** tab shows all groups on one dial, separated by dashed rings.
- A **pointer** (drag the dial, slider, ±1° buttons, or ▶ to sweep) shows which PLS are ON at a given crank angle.
- **Chip row** under the dial: the current angle, then a chip for every PLS on the dial (filled = ON, faded/dashed = OFF, LEAD tag in on-lead or off-lead). Tap a chip to select. Chips never change size as the angle moves (constant font weight; PLS with any leadtime always reserve room for the LEAD tag) so the pattern stays in place.
- **SPM** (strokes per minute, 5–50) sets the ▶ play speed and is used for leadtime.
- **Leadtime** (per-tab toggle next to *Delete tab*): adds `On lead ms` and `Off lead ms` fields to each PLS. On lead turns the PLS on that many ms before its start angle; off lead turns it off that many ms before its end angle (shown on the dial as a dark, pulsing "negated" zone at the end of the arc; row badge shows a dark OFF while in it). Degrees = `ms × SPM × 360 / 60000` (500 ms at 20 SPM = 60°), capped so on-time never exceeds 360°. Shown on the dial as a glowing, sparkling zone before the arc; rows/chips show `LEAD` while in it. Lead values are kept but ignored when the toggle is off.
- **Light / dark toggle** (moon/sun button in the header). Follows the device setting until toggled; the choice is saved under localStorage key `pls-timing-theme` and applied via `data-theme` on `<html>`. Pointer and selection rails are black in light mode, white in dark (`--pointer`, `--rail` tokens).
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
| `state` / `sample()` / `load()` / `save()` | Data model: `{ groups: [{ id, name, leadOn, items: [{ id, name, start, end, lead, leadOff, visible, color }] }], active, angle, spm }`. `active` is a group id or `'__all__'` for Everything. Stored under localStorage key `pls-timing-v1`. |
| `span()`, `leadOf()`, `offLeadOf()`, `isOn()`, `inLead()`, `inOffLead()`, `pt()`, `arcD()` | Angle/leadtime math and SVG arc path generation. |
| `drawDial()` | Renders the SVG dial (ticks, rings, arcs, pointer, centre read-out). |
| `drawTabs()`, `drawList()`, `rowHTML()` | Render the tab bar and the PLS rows. |
| Event handlers | Delegated listeners on `#tabs`, `#rows`, `#listHead`, plus dial pointer dragging and play/pause. |
| Import / export | JSON download and file upload. |

Typing in a row updates `state` and redraws only the dial (so the input keeps focus); structural changes (add/delete/toggle) redraw the list too.

## Publishing

Hosted with GitHub Pages from the `main` branch (root). Push to `main` and the site updates in about a minute.
