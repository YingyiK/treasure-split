# Treasure Split

A pirate-themed browser game that teaches **counting sort**, and why it is **stable**.

A crew has dug up 10 bags of treasure worth 0–4 gold bars. Sort them from smallest to largest
using counting sort, and keep bags of equal worth in the order they were dug up (the pirate code).

1. **Tally the loot**: toss each bag into the barrel of its worth (`count[arr[i]] += 1`).
2. **Chart the hold**: turn the counts into running totals (`count[v] += count[v-1]`).
3. **Stow the treasure**: walk the pile right to left and put each bag in crate `count[v] - 1`.

## Versions

| File | What it is |
| --- | --- |
| `index.html` | 2D version, drawn in one SVG |
| `3d.html` | 3D version on a canvas, with a small built-in renderer. Drag to look around, double-click to reset the view |

Both are single HTML files with no libraries, images, fonts or sound files. Open either one in a browser.

## Controls

- Phase 1: click a barrel or press `0`–`4`
- Phase 2: pick an answer or press `1`–`3`
- Phase 3: click a crate or press `0`–`9`
- `N`: new voyage · `M`: sound on/off
