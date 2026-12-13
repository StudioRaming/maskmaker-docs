---
id: matcap-gloss
title: MatCap Gloss
sidebar_position: 5
---

# MatCap Gloss

**Read this page** to bake specular gloss masks from the 5 built-in studio presets or your own MatCap texture using 3D Scene view handles.

**Output:** Grayscale or binary MatCap highlight mask for shader gloss and MatCap mask slots.

![MatCap Gloss tab showing Angel Ring preset and 3D sphere handles in Scene view](/img/screenshots/mm-211-02-matcap.png)

## Steps

1. Select a hair or outfit mesh in the Hierarchy and press `Load` (confirm `Edit mode ON` is active).
2. Open the top tab on the left rail: `MatCap Gloss`.
3. Pick one of the **Studio Gloss Presets** (`Soft`, `Angel Ring`, `Sharp`, `Top Glow`, `Rim Gloss`) or assign your own image to `MatCap Texture`.
4. In `Handles` mode, drag the **sphere and rotation handles** in the Scene view and adjust `Roundness`, `Intensity`, `Contrast`, and `Normal→Sphere`.
5. Choose `Grayscale` or `Binary` next to `Mask:`, then click `Save` and `Apply to Mat`.

## Key settings

| Setting | Description |
|---|---|
| Studio Gloss Presets | Five built-in presets: `Soft`, `Angel Ring`, `Sharp`, `Top Glow`, `Rim Gloss` |
| `Recently Used` | Re-assigns recently selected MatCap textures in one click |
| `Roundness` | Lower spreads highlights wider; higher tightens into a round sphere |
| `Normal→Sphere` | `0` uses real mesh normals; `1` bakes against virtual-sphere normals |
| `Advanced` / `Post-Process` | Fine-tunes sphere radius/center, gloss rotation, blur, and levels |

## Refining with islands & brush

Switch mode keys (`1-5`) to `Island+` / `Island-` to restrict coverage to specific strands, or `Brush+` / `Brush-` to paint/erase directly in the Scene view or **2D Studio Canvas**. -> [Free Mask & Brush](/tabs/paint)

## Combining options & output

Non-destructive post-process controls and island/brush edits apply cleanly during baking. -> [Workspace & Mask Output](/concepts/layer-stack)

## Saving

Output PNGs are grayscale with `sRGB` turned off automatically. -> [sRGB & Import Settings](/concepts/srgb-and-import-settings)

## Where to plug it

After `Save`, keep `As a mask` selected and wire into your shader's MatCap mask slot with `Apply to Mat` (see [lilToon](/shaders/liltoon) and sibling shader guides).
