---
id: installation
title: Installation
sidebar_position: 1
---

# Installation

**Read this page** to install Mask Maker 2.1.1 into your Unity project, open the window, and verify the setup.

## Steps

1. Open **Atelier Manager** inside your Unity project and sign in with your Atelier account.
2. Find **Mask Maker** (`2.1.1`) and click **Install / Update**. Everything is placed under one folder: `Assets/StudioRaming/MaskMaker`.
3. If importing a `.unitypackage` manually (`Assets > Import Package > Custom Package...`), import the full package without unchecking items.
4. After compilation finishes, open the window from **StudioRaming > Mask Maker**.

:::tip[Keep every file checked during manual import]
Excluding scripts or editor resources from the package import list causes broken references. Keep all items checked; to remove the tool later, delete the `Assets/StudioRaming/MaskMaker` folder.
:::

## Verify the install

| Check | Expected state |
|---|---|
| Folder | `Assets/StudioRaming/MaskMaker` exists |
| Menu | **StudioRaming > Mask Maker** is visible |
| Console | No Mask Maker compile errors |
| Header | Top right shows `Docs`, `Patch notes`, and the language dropdown (`한국어` / `English` / `日本語`) |

## Requirements

| Item | Value |
|---|---|
| Unity | 2019.4 ~ Unity 6 (6000.0, 6000.3 LTS) |
| Render Pipeline | Built-in RP · URP |
| Target | Editor only (excluded from runtime builds) |

Mask Maker is an **Editor-only tool**. Only baked PNG textures and split mesh assets stay in your build output; the tool itself is never included.

## Switching language

Pick **한국어 / English / 日本語** from the top-right dropdown. The choice is saved in EditorPrefs and shared with other StudioRaming tools.

## Upgrading from 1.x or 2.0 {#update-from-1x}

1. Back up your Unity project first.
2. If you bought 1.x or 2.0 on BOOTH, open **My Page > My Licenses** on Atelier and claim your Atelier license at no extra cost.
3. If the project previously held a `.cs` source edition of Mask Maker, **delete that old source folder first** so classes do not collide with the 2.1.1 DLL.
4. Install Mask Maker 2.1.1 via **Atelier Manager**. Baked PNG masks and material slots from 1.x and 2.0 remain compatible.

## Where data is stored

| Data | Location | On update |
|---|---|---|
| Custom shader profiles (Combiner) | `<Project>/MaskMakerProfiles/*.json` | Kept |
| Recovery snapshots & cache | `<Project>/Library/StudioRaming/MaskMaker/` | Kept (cache folder) |

-> [Settings & Presets](/reference/settings-and-presets)

## Uninstalling

Delete the `Assets/StudioRaming/MaskMaker` folder. Exported textures and split meshes live in your avatar folders and remain intact.

## Next

-> [First Mask](/getting-started/first-mask)
