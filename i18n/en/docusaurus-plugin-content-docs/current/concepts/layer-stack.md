---
id: layer-stack
title: Workspace & Mask Output
sidebar_position: 4
---

# Workspace & Mask Output

**Read this page** to see how Edit mode, per-tab filters, brush refinements, `Save`, and `Apply to Mat` work together inside the unified 2.1.1 workspace.

## Edit mode & live preview

| State | Behavior |
|---|---|
| `Edit mode ON` | Shows live mask preview in the Scene view and enables handle, strand, and brush editing |
| `Edit mode OFF` | Displays the original material look and returns Scene view to standard Unity controls |
| `Auto` | Automatically turns on `Edit mode ON` whenever you run `Load` or switch tabs |

In the Scene floating pill bar, press `Before(B)` to glance at the unedited avatar and `Display: Actual/Contrast(V)` to toggle preview contrast.

## Tab filters & post-processing {#방법-조합}

In 2.1.1, non-destructive combinations live directly inside each creation tab rather than a separate layer-stack panel.

- **Gradient / Edge Fade**: Layer directional gradients or smooth edge falloff over selected strands in [Bridge Mask](/tabs/bridge-mask) and [Free Mask](/tabs/paint).
- **Non-destructive Post-Process**: Expand the Post-Process foldout in any mask tab to apply soft blur, contrast, or level tuning without altering source inputs.
- **Island+ / Island- & Brush+ / Brush-**: Refine generated masks (MatCap, Gradient, AO) or bridge selections directly in the Scene view or **2D Studio Canvas** with the [paint brush](/tabs/paint).

## Saving & loading presets {#레이어-저장}

Open `Presets` at the bottom of the left rail to save the current tab's settings and reuse them across outfits or avatars.

## Mask output & slot apply {#마스크-출력}

Set **Texture Size** and **Padding** (UV border dilation in pixels) at the bottom, then press `Save` or `Save As...`.

| Item | Description |
|---|---|
| `Save` | Bakes all loaded meshes into a single PNG near source textures (`sRGB` turned off automatically) |
| `Save As...` | Lets you pick a custom file name and folder path |
| `As a mask / As the texture` | Chooses grayscale mask slot binding vs color/alpha texture binding |
| `Slot:` & `Apply to Mat` | Picks the filtered slot and wires the baked PNG directly into the material |

If a PNG at the same path was modified outside Mask Maker, you are prompted before overwriting.

## Earlier 1.x and 2.0 files

The 2.0 layer-list window, groups, and stencil/image layers were retired in 2.1 in favor of this single-window workflow, while previously baked mask PNGs and material bindings continue to work.

## Undo & auto-preservation {#되돌리기와-자동-보존}

- **Undo steps**: Each brush stroke, island selection change, and `Apply to Mat` registers cleanly with Unity Undo (`Ctrl+Z` / `Ctrl+Y`).
- **Auto-preservation**: Unsaved edits survive script reloads and Play mode, and after an unexpected shutdown a recovery banner lets you restore or discard cached state.

-> [Troubleshooting](/troubleshooting)
