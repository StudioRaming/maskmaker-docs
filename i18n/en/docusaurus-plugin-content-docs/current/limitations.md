---
id: limitations
title: Known limitations
sidebar_position: 910
---

# Known limitations

**Read this page** to review intentional boundaries and design scope for Mask Maker 2.1.1.

## Environment

| Item | Scope |
|---|---|
| Unity | 2019.4 ~ Unity 6 (6000.0, 6000.3 LTS) |
| Render Pipeline | Built-in RP · URP |
| Execution | Editor only (no runtime API) |
| Platform | Unity Editor (developed and tested on Windows) |

## During Play mode

- **`Load`, editing, and apply actions pause during Play mode** so transient Play state is never baked over project assets.
- Exiting Play mode resumes editing normally.

## Memory recovery

- If writing recovery files to disk fails, emergency snapshots stay in memory only and are lost when the Unity process exits.

## Shaders & slot picker

- One-click `Apply to Mat` supports **MingToon, NiloToon, lilToon, and Poiyomi**. Other shaders accept the baked PNG via manual Inspector assignment.
- `As a mask` mode hides spherical MatCap lookup maps (`_MatcapMap*`) and tangent-space normal/bump maps (`_BumpMap`, `_NormalMap*`). Switch to `As the texture` to bind texture layers directly.

## Mesh & packing tools (`Slot Split`, `Combiner`)

- When a selection references **more than 50 materials**, automatic rescanning pauses; click `Scan` manually.
- Already-packed textures and alpha-channel textures are excluded automatically with reasons listed.
- **Original mask files are never deleted** by Combiner; clean them up manually once verified.
- lilToon slots always read the **R channel**, allowing one lilToon slot per pack.
- `Slot Split` reassigns submesh triangles only without splitting vertices, and only overwrites assets carrying matching Mask Maker ownership and source GUID metadata.

## Brush, AO & Gradient

- `X mirror` painting assumes **symmetric geometry/UVs**; asymmetric models may not mirror cleanly.
- `AO Map` baking requires **Read/Write Enabled** on target meshes (the inline prompt can turn it on for model assets).
- If a Gradient reference bone cannot be resolved, baking falls back to world coordinates.

## Settings

- Tab values and UI language live in **global `EditorPrefs`** across Unity projects.
- Custom shader profiles live in `<Project>/MaskMakerProfiles/` and travel with your project.

-> [Settings & Presets](/reference/settings-and-presets)
