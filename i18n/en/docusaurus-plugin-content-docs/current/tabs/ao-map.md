---
id: ao-map
title: AO Map
sidebar_position: 6
---

# AO Map

**Read this page** to bake surface ambient occlusion (AO) and cavity masks for mesh crevices, folds, and normal bumps.

**Output:** Grayscale AO (or inverted cavity) mask that stays seamless across UV boundaries.

![AO Map tab showing baked occlusion in the 2D Studio Canvas alongside MAYO in Scene view](/img/screenshots/mm-211-08-ao.png)

## Steps

1. Select target meshes in the Hierarchy and click `Load`.
2. Open the fifth tab on the left rail: `AO Map`.
3. Even while background calculation (`Computing AO %`) runs, you can adjust `Search Radius (world)`, `Strength`, `Contrast`, `Samples`, or islands and brush strokes.
4. If mesh Read/Write is disabled, click `Turn on Read/Write` in the inline prompt.
5. Click `Save` and wire the slot with `Apply to Mat`.

## Key settings

| Setting | Description |
|---|---|
| `Search Radius (world)` / `Radius: auto` | Occlusion ray distance; `Radius: auto` scales automatically to loaded avatar height |
| `Strength` / `Contrast` | Controls occlusion intensity and sharpness |
| `Invert to Cavity (bright)` | Off darkens crevices (AO); On brightens crevices (Cavity) |
| `Samples` | Higher sample counts produce smoother results with longer bake times |
| `Normal bumps` / `Bump strength` | Includes the material's active normal map relief in the AO bake |
| `Unchecked meshes still shade` | Lets unchecked meshes (such as bangs over forehead or clothes over body) cast occlusion |
| `Preview blend` | Switch between `AO map` and `Multiply on base` in Scene view |

## Seam-free 3D calculation & brush touch-ups

Because AO rays sample the 3D surface, results stay continuous across UV seams. Switch mode keys (`1-5`) to `Island+` / `Island-` or `Brush+` / `Brush-` for manual touch-ups. -> [Free Mask & Brush](/tabs/paint)

## Saving

Output PNGs disable `sRGB` automatically. -> [sRGB & Import Settings](/concepts/srgb-and-import-settings) · [Workspace & Mask Output](/concepts/layer-stack)
