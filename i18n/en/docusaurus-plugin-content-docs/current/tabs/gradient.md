---
id: gradient
title: Gradient
sidebar_position: 3
---

# Gradient

**Read this page** to author directional masks with the multi-stop bar and interactive Scene view handles.

**Output:** Smoothly interpolated mask between start (`0%`) and end (`100%`) handles.

![Gradient tab showing stop bar and Scene view Start, Move, and End handles](/img/screenshots/mm-211-03-gradient.png)

## Steps

1. Select a mesh in the Hierarchy and click `Load`.
2. Open the second tab on the left rail: `Gradient`.
3. Adjust key points on the top stop bar (`Color here`, `Strength here (%)`) or use presets (`White→Black`, `Black→White`, `Invert Colors`).
4. Set axis presets (`Direction:`), drag the **Start (0%) / Move / End (100%)** handles in the Scene view (`Handles` mode), or drag across the Scene view (`Shift` snaps to 45 deg).
5. Tune `Reset Range`, `Advanced`, and `Post-Process`, then click `Save` and `Apply to Mat`.

Click an empty spot on the stop bar to insert a key point; drag a point far up/down or press `Remove this point` to delete it.

## Refining with islands & brush

Use mode keys (`1-5`) to switch to `Island+` / `Island-` (similar to [Bridge Mask](/tabs/bridge-mask)) or `Brush+` / `Brush-` for freehand touch-ups. -> [Free Mask & Brush](/tabs/paint)

## Preview mode & output

Changing `Preview blend` only affects Scene view compositing and never alters the baked output. -> [Workspace & Mask Output](/concepts/layer-stack)

## Saving

Grayscale output PNGs automatically disable `sRGB`. -> [sRGB & Import Settings](/concepts/srgb-and-import-settings)
