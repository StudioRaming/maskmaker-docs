---
id: troubleshooting
title: Troubleshooting
sidebar_position: 900
---

# Troubleshooting

**Read this page** to narrow down the most common symptoms step by step.

## I assigned the mask, but nothing changed

Check these items in order (step 1 resolves most cases):

1. Verify **sRGB (Color Texture)** is unchecked on the texture importer. Gamma conversion breaks mask thresholds.
   -> [sRGB & Import Settings](/concepts/srgb-and-import-settings)
2. If the shader slot has a **channel selector** (R/G/B/A), make sure it matches the channel containing your mask data.
3. Ensure the parent feature toggle is turned on (`Rendering Mode` / feature toggles in lilToon, `~ Enabled` in MingToon, stack layer toggle in NiloToon).
4. Verify the material reads the same UV channel (`UV0-UV3`) used during baking.

## The effect appears inverted

Either the shader slot's **Invert** toggle is turned on, or black and white were swapped when creating the mask.

Toggle **Invert** off on the shader first before re-baking the mask.

## The avatar turns white or flat during preview

In `Edit mode ON`, `Display: Contrast (V)` or a solid white preview overlay highlights coverage cleanly while leaving your real material untouched. Toggle `Edit mode OFF` or press `Before(B)` to inspect the original look.

## Mask edges look jagged or blocky

1. Increase **Padding** at the bottom of the window to dilate UV borders outward across seams.
2. Increase **Texture Size** (for example `512` → `1024` or `2048`).
3. Check whether the mask boundary sits directly on a **UV seam**.

Texture compression can also bleed across channels, especially in [packed RGBA textures](/concepts/channels-and-packing). -> [sRGB & Import Settings](/concepts/srgb-and-import-settings)

## A button is disabled or a slot is missing

- If `Save` is grayed out, confirm you selected a mesh in the Hierarchy and pressed `Load`.
- Looking for a spherical MatCap texture or normal map slot? Switch from `As a mask` to `As the texture` in the apply bar (`As a mask` filters to mask and sensitivity slots only).
- Hover any button to see its tooltip condition.

## Scene clicks won't select another object

While `Edit mode ON` is active, normal Scene left-clicks stay locked on the loaded mesh. Select another object in the Hierarchy and click `Load`, or toggle `Edit mode OFF`. `Alt` + drag Scene orbiting still works normally.

-> [Hotkeys](/reference/hotkeys)

## My edits are missing after an unexpected shutdown

When Unity recovers after a crash, a **recovery banner** lets you restore or discard cached state.

-> [Workspace & Mask Output](/concepts/layer-stack)

## The brush won't paint on the mesh or 2D Studio Canvas

Make sure `Brush+` or `Brush-` is active in the mode bar. When `Strand` or `Handles` is active instead, clicking inside the **2D Studio Canvas** selects UV islands.

-> [Free Mask & Paint Brush](/tabs/paint)

## My shader is missing from Combiner auto-optimization

Built-in profiles cover NiloToon, Poiyomi, and lilToon. Add custom shaders through a **JSON shader profile**.

-> [Combiner: Shader Profiles](/tabs/combiner#셰이더-프로파일)

## Still stuck?

Email **studioraming@gmail.com** with your Unity version, render pipeline, shader name, tab used, and symptom details.
