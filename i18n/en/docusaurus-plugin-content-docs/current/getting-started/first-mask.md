---
id: first-mask
title: Creating your first mask
sidebar_position: 2
---

# Creating your first mask

**Read this page** to follow the full 2.1.1 workflow from `Load` and editing across the 7 tabs and **2D Studio Canvas** to baking with `Save` and connecting a slot with `Apply to Mat`.

## Three steps

1. Select a hair or outfit object in the Hierarchy and click `Load` in the top bar (with `Auto` checked, `Edit mode ON` starts automatically).
2. Pick a creation tab on the left rail (**MatCap Gloss**, **Gradient**, **Bridge Mask**, **Free Mask**, or **AO Map**) and refine your mask in the Scene view or the docked **2D Studio Canvas**.
3. Check **Texture Size / Padding** at the bottom, click `Save`, then choose `As a mask` or `As the texture`, pick the target `Slot:`, and press `Apply to Mat`.

White (`1`) applies the shader effect; black (`0`) hides it.

![Bottom Save and Apply bar showing As a mask, Slot dropdown, Apply to Mat, and Before/After](/img/screenshots/mm-211-05-apply-slots.png)

## Window layout

| Area | Role |
|---|---|
| Top bar | `Load` (target mesh), `Edit mode ON/OFF`, `Auto` (auto-enters Edit mode on load/tab switch) |
| Left rail (top) | `MatCap Gloss`, `Gradient`, `Bridge Mask`, `Free Mask`, `AO Map`, `Slot Split`, `Combiner` |
| Left rail (bottom) | `UV Canvas` (toggle right pane), `Presets`, `Guide` |
| Center column | Active tab controls, collapsible post-processing, `Save` / `Save As...` |
| 2D Studio Canvas | Auto-splits on the right when width >= `720px`. `Result`, `Mask`, `Selection`, `Wire`, `UV0-UV3`, `Scene link` |
| Scene floating bar | Mode buttons (`1-5`), `Before(B)`, `Display: Actual/Contrast(V)`, `Fit`, `Bake` |

## Using the 2D Studio Canvas

- **4 view modes**: Switch among `Result` (mask previewed over texture), `Mask`, `Selection` (gold island outlines), and `Wire`.
- **Islands & 2D brush**: Click islands or press `All`, `None`, or `Inv` to sync selections with the Scene view (`Scene link`). Switch on `Brush+` or `Brush-` to paint directly inside the 2D canvas.

## Save & Apply to Mat (Slot filtering)

1. `Save` writes a PNG near your source textures with `sRGB` automatically disabled for grayscale masks.
2. Once saved, the apply strip appears at the bottom:
   - `As a mask`: Assigns a grayscale intensity mask. In 2.1.1, spherical MatCap textures (`_MatcapMap*`) and tangent-space Normal/Bump maps (`_BumpMap`, `_NormalMap*`) are excluded so only valid **mask and sensitivity slots** appear.
   - `As the texture`: Assigns a color/alpha texture directly to a texture layer slot.
3. **Surface Stack priority**: `_StackTexture01..NN` slots sort first in numeric order in both the apply list and `Slot:` dropdown.
4. Click `Apply to Mat` to wire the mask into the material (and auto-enable its parent feature toggle if needed).
5. Use `Before/After` to compare results or `Ctrl+Z` to undo. Changing RGBA channels in the Inspector follows -> [Channels & Packing](/concepts/channels-and-packing#channel-change).

Shader guides -> [lilToon](/shaders/liltoon) · [Poiyomi](/shaders/poiyomi) · [MingToon](/shaders/mingtoon) · [NiloToon](/shaders/nilotoon)

## Which tab should I pick?

| Goal | Tab |
|---|---|
| Hair angel-ring or rim gloss mask | [MatCap Gloss](/tabs/matcap-gloss) |
| Top-to-bottom hair or cloth fade | [Gradient](/tabs/gradient) |
| Highlight streaks on hair strands | [Bridge Mask](/tabs/bridge-mask) |
| Freehand 2D/3D painting or strand isolation | [Free Mask](/tabs/paint) |
| Mesh crevice / cavity occlusion shading | [AO Map](/tabs/ao-map) |
| Move strands onto another material slot | [Slot Split](/tabs/slot-split) |
| Pack masks into one RGBA texture | [Combiner](/tabs/combiner) |

## Next

-> [What is a mask](/concepts/what-is-a-mask) · [Workspace & Mask Output](/concepts/layer-stack) · [sRGB & Import Settings](/concepts/srgb-and-import-settings)
