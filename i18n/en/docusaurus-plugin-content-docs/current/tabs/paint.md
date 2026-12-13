---
id: paint
title: Free Mask & Paint Brush
sidebar_position: 1
---

# Free Mask & Paint Brush

**Read this page** to isolate strands or paint directly in the Scene view and **2D Studio Canvas** with `Brush+` and `Brush-`.

**Output:** Custom isolated and hand-painted mask.

![Free Mask tab painting directly across UV islands inside the 2D Studio Canvas](/img/screenshots/mm-211-04-brush-uv.png)

## Steps

1. Select a mesh in the Hierarchy and press `Load` (`Edit mode ON`).
2. Open the fourth tab on the left rail: `Free Mask`.
3. Click strands in the Scene view under `Strand` (`1`), or switch to `Brush+` (`2`) / `Brush-` (`3`) to paint on the 3D mesh or inside the **2D Studio Canvas**.
4. Optionally turn on `Gradient`, `Edge Fade`, or `Post-Process`.
5. Click `Save` and bind to a slot with `Apply to Mat`.

Note: If no strands are selected and no brush strokes are painted, saving writes an empty (all-black) mask.

## Brush options & 2D Studio Canvas

- Enabling `Brush+` or `Brush-` reveals `Size`, `Strength`, `Softness`, `X mirror`, `Pen pressure`, `Fill island`, and `Clear` controls.
- **Unified 2D / 3D brush**: Strokes in the Scene view and strokes inside the docked **2D Studio Canvas** share settings and the same `Ctrl+Z` Undo stack.
- `Fill island`: Mark UV islands first in the canvas `Selection` mode, then press `Fill island` to flood-fill or erase them cleanly.

## Shortcuts

Shortcuts for brush size (`[`, `]`), Add/Remove toggle (`X`), mode keys (`1-5`), and `Before/After` (`B`) are listed under -> [Hotkeys](/reference/hotkeys).

## Pen pressure {#펜-필압}

Enabling `Pen pressure` maps tablet stylus pressure to brush stroke response.

- Off uses fixed slider values matching mouse input.
- On scales stroke pressure dynamically from your tablet pen.

## Brush touch-ups on other tabs {#칠하기-보정}

In [MatCap Gloss](/tabs/matcap-gloss), [Gradient](/tabs/gradient), [Bridge Mask](/tabs/bridge-mask), and [AO Map](/tabs/ao-map), switching the top bar to `Brush+` or `Brush-` paints adjustments directly on top of the generated mask without overwriting the tab's generator settings. -> [Workspace & Mask Output](/concepts/layer-stack)

## Saving

Grayscale PNG outputs disable `sRGB` automatically. -> [sRGB & Import Settings](/concepts/srgb-and-import-settings)
