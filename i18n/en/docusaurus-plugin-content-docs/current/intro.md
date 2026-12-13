---
id: intro
title: Introduction to Mask Maker
sidebar_label: Introduction
slug: /
---

# Mask Maker

**An all-in-one Unity Editor tool for authoring avatar hair and outfit texture masks right inside Unity.** In 2.1.1, a unified window brings together 7 creation tabs on the left and a docked **2D Studio Canvas** on the right: select targets with `Load`, edit live in `Edit mode ON`, and connect baked masks to shader slots with `Save` and `Apply to Mat`.

:::info[Free update for 1.x and 2.0 buyers]
BOOTH 1.x and 2.0 buyers can claim an Atelier license at no extra cost under **My Page > My Licenses** on Atelier and install 2.1.1 via **Atelier Manager**. -> [Installation & upgrading](/getting-started/installation#update-from-1x)
:::

![Mask Maker 2.1.1 workspace with Scene view live preview and right-hand 2D Studio Canvas](/img/screenshots/mm-211-01-hero.png)

## The 7 Tabs

The left rail houses **5 mask creation tabs** and **2 mesh/packing tools**, plus the bottom utility toggles (`UV Canvas`, `Presets`, `Guide`).

| Tab | What it builds | Typical use |
|---|---|---|
| [MatCap Gloss](/tabs/matcap-gloss) | Highlights baked from 5 studio presets or a MatCap texture | Angel rings, rim gloss, targeted specular areas |
| [Gradient](/tabs/gradient) | Directional mask controlled by Scene handles and stop bar | Hair-tip fades and outfit hem gradients |
| [Bridge Mask](/tabs/bridge-mask) | Strand-level mask by ratio, thickness, seed, or direct clicks | Highlight hair strands and selective accents |
| [Free Mask](/tabs/paint) | Strand isolation plus 2D/3D paint brush mask | Freehand painting/erasing and custom regions |
| [AO Map](/tabs/ao-map) | 3D surface ambient occlusion and cavity mask | Mesh crevice shading with optional normal bumps |
| [Slot Split](/tabs/slot-split) | New mesh with chosen strands split into another material slot | Separating submeshes for different shader settings |
| [Combiner](/tabs/combiner) | Packs multiple masks into one RGBA texture and rebinds slots | Lowering texture count on NiloToon, Poiyomi, and lilToon |

## Workflow in 2.1.1

- **Single window with automatic 2D split**: Widening the window to `720px` or more splits the **2D Studio Canvas** on the right with `Result`, `Mask`, `Selection`, and `Wire` modes synced via `Scene link`.
- **Non-destructive Edit mode**: `Edit mode ON` previews edits live in the Scene view without altering original materials or texture files. Switch to `Edit mode OFF` at any time for normal Scene manipulation.
- **One-click slot apply & compare**: After `Save`, choose `As a mask` or `As the texture`, pick the `Slot:`, press `Apply to Mat`, and inspect `Before/After` or revert with `Ctrl+Z`.

## Requirements

| Item | Value |
|---|---|
| Unity | 2019.4 ~ Unity 6 (6000.0, 6000.3 LTS) |
| Render Pipeline | Built-in RP · URP |
| Languages | Korean · English · Japanese (switch at top right) |
| Install folder | `Assets/StudioRaming/MaskMaker` (via Atelier Manager) |

Auto slot assignment supports lilToon, Poiyomi, MingToon, and NiloToon; for any other shader, assign the saved PNG directly in the Inspector.

## Where to start

- Installing and linking BOOTH licenses -> [Installation](/getting-started/installation) · [First Mask](/getting-started/first-mask)
- Mask basics and export flow -> [What is a mask](/concepts/what-is-a-mask) · [Workspace & Mask Output](/concepts/layer-stack)
- Shader setup -> [lilToon](/shaders/liltoon) · [Poiyomi](/shaders/poiyomi) · [MingToon](/shaders/mingtoon) · [NiloToon](/shaders/nilotoon)
- When something looks wrong -> [Troubleshooting](/troubleshooting)
