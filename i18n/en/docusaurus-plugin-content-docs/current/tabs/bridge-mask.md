---
id: bridge-mask
title: Bridge Mask
sidebar_position: 4
---

# Bridge Mask

**Read this page** to generate hair-strand highlight (bridge) masks by strand ratio, seed, or direct clicking in the Scene view and **2D Studio Canvas**.

**Output:** Strand-selective mask isolating chosen hair strands.

![Bridge Mask tab showing 34 of 56 hair strands highlighted in Scene view and 2D Studio Canvas](/img/screenshots/mm-211-01-hero.png)

## Steps

1. Select a hair mesh in the Hierarchy and click `Load` (`Edit mode ON`).
2. Open the third tab on the left rail: `Bridge Mask`.
3. Pick strands using `Strand Ratio (%)`, `Strand Thickness (face %)`, and `Randomize` seed, or click individual strands in the Scene view / **2D Studio Canvas** under `Strand` mode.
4. Optionally enable `Gradient`, `Edge Fade`, and `Post-Process`.
5. Click `Save` and wire the slot with `Apply to Mat`.

## Key settings

| Setting | Description |
|---|---|
| `Strand Ratio (%)` | Percentage of hair strands randomly selected |
| `Strand Thickness (face %)` | Keeps only the central strip of each strand when lowered |
| `Seed` / Randomize | Deterministic strand selection for a given seed |
| `Tint (preview)` | Changes only the Scene view overlay color |
| `Filters & Advanced` | `Size Filter (smallest N% only)`, `Front Strands Only`, `Skip Strand Selection (whole area)` |
| `Gradient` / `Edge Fade` | Adds directional fade or soft border falloff along each strand |

## Scene view & 2D Studio Canvas sync

In `Strand` mode (`1`), clicking strands in the Scene view toggles them live alongside the yellow `Selection` outlines in the docked **2D Studio Canvas**. Switch to `Brush+` / `Brush-` (`2-3`) for freehand touch-ups. -> [Free Mask & Brush](/tabs/paint)

See also -> [Hotkeys](/reference/hotkeys) · [Gradient](/tabs/gradient) · [MatCap Gloss](/tabs/matcap-gloss) · [Workspace & Mask Output](/concepts/layer-stack)

## Saving

Baked PNGs disable `sRGB` automatically. -> [sRGB & Import Settings](/concepts/srgb-and-import-settings)
