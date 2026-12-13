---
id: hotkeys
title: Hotkeys
sidebar_position: 1
---

# Hotkeys

**Read this page** for a single-screen reference of Scene view and **2D Studio Canvas** shortcuts in Mask Maker 2.1.1.

## Common

| Control | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `1` - `5` | Switch top sub-mode (`Handles / Strand / View · Island+ · Island- · Brush+ · Brush-` depending on tab) |
| `B` | Toggle `Before(B)` comparison while editing |
| `V` | Switch Scene preview display (`Actual ↔ Contrast`) |
| `Esc` | Cancel an active drag or stroke |

## Scene brush (`Brush+` / `Brush-`)

| Key | Effect |
|---|---|
| `X` | Toggle between `Brush+` and `Brush-` |
| `[` / `]` | Decrease / increase brush size |
| `,` / `.` | Decrease / increase brush strength |
| `F` | Adjust brush size while dragging |
| `Shift+F` | Adjust brush strength while dragging |
| `Shift` + drag (Gradient) | Snap Scene gradient angle in 45-degree steps |

## 2D Studio Canvas

| Control | Result |
|---|---|
| Click / drag | Toggle a UV island or marquee-select (paints instead when a brush mode is active) |
| `Shift` + click / drag | Add islands to selection |
| `Ctrl` + click / drag | Remove or toggle islands from selection |
| Mouse wheel | Zoom canvas in / out |
| Middle / Right drag | Pan canvas |
| `Space` + drag | Pan canvas |
| `F` | `Fit` entire UV layout into view |
| `Esc` | Cancel active drag rectangle |

## Bridge, Free Mask & Slot Split (Scene strand picking)

| Control | Result |
|---|---|
| Click (`Strand` mode / `Edit mode ON`) | Toggle a hair strand (or assign to target slot in Slot Split) |
| `Ctrl` + click / drag | Pick or toggle multiple strands |
| `Alt` + drag | Orbit Scene camera (standard Unity) |

## Scene clicking while editing

While `Edit mode ON` is active, normal Scene left-clicks stay locked on the loaded target mesh. To switch targets, select another object in the Hierarchy and click `Load`, or toggle `Edit mode OFF`.
