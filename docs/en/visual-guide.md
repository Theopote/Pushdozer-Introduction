# Visual UI Guide

Layout reference to help you find features quickly. In-game screenshots live under `docs/assets/`; below are layout diagrams and a capture checklist.

## Screenshot checklist

Each major feature needs **before → brush preview → after** shots with key parameters labeled:

| Priority | Feature | Suggested settings | Asset path |
|----------|---------|-------------------|------------|
| 1 | Excavate + Box leveling | Excavate, Box 8×8×3, Lock height | `assets/workflows/excavate-*.png` |
| 2 | Smooth variant comparison | Same terrain, 4 variants | `assets/modes/smooth-*.png` |
| 3 | Brush select & preview | Sphere wireframe → result | `assets/shapes/sphere-*.png` |
| 4 | Shoreline presets | Beach/Embankment/Muddy/Rocky | `assets/modes/shoreline-*.png` |
| 5 | Batch plant | Trees, 30% density | `assets/modes/plant-*.png` |

Placeholder (replace with in-game captures):

![Excavate workflow placeholder](../assets/workflows/excavate-placeholder.svg)

| Feature | Placeholder |
|---------|-------------|
| Smooth variants | ![](../assets/modes/smooth-placeholder.svg) |
| Sphere brush | ![](../assets/shapes/sphere-placeholder.svg) |
| Shoreline presets | ![](../assets/modes/shoreline-placeholder.svg) |
| Batch plant | ![](../assets/modes/plant-placeholder.svg) |

---

## 1. Obtaining the Pushdozer

```
Creative mode → Inventory → Tools tab → Pushdozer
```

| Detail | Value |
|--------|-------|
| Stack size | 1 (non-stackable) |
| Holding | Main hand or offhand for config (K) and operations (right-click) |

<!-- Screenshot placeholder: Pushdozer in Creative Tools tab -->

---

## 2. Left-Docked Config Sidebar (K key)

The sidebar docks to the left edge without pausing or blurring the 3D world so you can inspect the live brush preview while tweaking values:

```
┌─────────────────────────────────┐  ┌──────────────────────────────┐
│     Pushdozer Configuration     │  │   Select Work Mode (Flyout)  │
├─────────────────────────────────┤  ├───────────────┬──────────────┤
│ ▎Work Mode                      │  │ ☑ Excavate    │   Place      │
│ [Excavate Mode               ▶] │──▶   Smooth      │   Roughen    │
│ [Select Blocks to Destroy     ] │  │   Convert     │   Bone Meal  │
│                                 │  │   Batch Plant │   Shoreline  │
│ ▎Brush Shape                    │  │   Fluid Fill  │   Two-Pt Ramp│
│ [Box                         ▶] │  └───────────────┴──────────────┘
│ Length: █████░░░░░ 5            │
│ Width:  █████░░░░░ 5            │
│ Height: █████░░░░░ 5            │
│ [☑Center] [Bottom] [Top]        │
│                                 │
│ ▎Height Config                  │
│ [Lock Current Y (Y=64)       ▶] │
│ [Elevation Grid: On           ] │
│                                 │
│ ▎Display Mode                   │
│ [None       ] [☑ Wireframe    ] │
│ [Point Cloud] [Surface        ] │
│                                 │
│ ▎Maximum Operation Distance     │
│ Max Distance: ████░░░░░░ 20     │
│ [Status HUD: On               ] │
├─────────────────────────────────┤
│ [        Save and Close       ] │
└─────────────────────────────────┘
```

| Section | Shortcut | Description |
|---------|----------|-------------|
| Work Mode ▶ | `G` | 2-column flyout grouped into 4 categories for 11 modes; mode params inline below |
| Brush Shape ▶ | `U` / `Ctrl+Scroll` | 2-column flyout for 8 shapes; inline size sliders + anchor (Center/Bottom/Top) + Edge Falloff (Smooth/Roughen/Flatten) |
| Height Config ▶ | — | Flyout for 4 height modes; inline Y slider/re-lock + 3D Elevation Grid toggle |
| Display Mode | `V` | 2×2 one-click preview grid |
| Max Operation Distance | `↑`/`↓` / `Alt+Scroll` | Distance slider (1–99) + Status HUD toggle |
| Save and Close | `Esc` / `K` | Save locally and sync to server |

<!-- Screenshot placeholder: full left-docked config sidebar with flyout -->

---

## 3. Work Mode Flyout Selector

Click **Work Mode ▶** to open the 2-column flyout to the right grouped into **Terrain Shaping / Surface & Texture / Vegetation / Fluids & Engineering**, listing all **11** work modes (including **Flatten to Height**, **Fluid Fill/Drain**, and **Two-Point Ramp**). Click any section header to collapse or expand its card.

<!-- Screenshot placeholder: 2-column work mode flyout -->

---

## 4. Smooth Inline Controls

```
┌─────────────────────────────┐
│ ▎Work Mode                  │
│ [Smooth                  ▶] │
│ [☑Standard ] [  Adaptive  ] │
│ [  Raise   ] [  Lower     ] │
│ Smooth Strength: ████░ 50%  │
└─────────────────────────────┘
```

- Selected variant shows ☑ and a gold border
- Hover buttons for algorithm tooltips
- Raise/Lower relabels the slider to Raise Strength / Lower Strength

<!-- Screenshot placeholder: smooth inline controls -->

---

## 5. Surface Convert Inline Controls (with Slope Filter)

```
┌─────────────────────────────┐
│ ▎Work Mode                  │
│ [Surface Convert         ▶] │
│ [🌿] [×] ██████░░░░ 60%     │  ← icon + delete + % slider
│ [🟫] [×] ████░░░░░░ 40%     │
│ [Distribution: Natural      ]│
│ [Slope Filter: Flat Only    ]│
│ Slope Angle: ████░░░░░░ 35°  │
│ [Allow artificial: Off      ]│
│ [Add Block  ] [Split Evenly ]│
└─────────────────────────────┘
```

<!-- Screenshot placeholder: surface convert inline controls -->

---

## 6. Block Selection Screen (Excavate)

```
┌──────────────────────────────────────────┐
│  Select Blocks to Destroy                │
│  [Search blocks...                    ]  │
│  [Terrain][Ores][Wood][Leaves]...        │
├──────────────────────────────────────────┤
│  □ □ ■ □ □ □ □ □                        │
│  □ ■ □ □ □ □ □ □                        │  ■ = selected
│  ...                                     │
├──────────────────────────────────────────┤
│  Selected: 12 / Total: 847               │
│  [Select All] [Deselect All] [Confirm]   │
└──────────────────────────────────────────┘
```

<!-- Screenshot placeholder: block selection screen -->

---

## 7. Height Config Panel

```
┌─────────────────────────────┐
│   Height Configuration    │
├─────────────────────────────┤
│ [Follow Player] [Lock Once]│
│ [No Limit]    [Custom]     │
│ Height: ████████░░ Y=64    │  ← custom only
└─────────────────────────────┘
```

<!-- Screenshot placeholder: height config panel -->

---

## 8. In-Game Preview, 3D Guides & Status HUD

| Visual | Appearance |
|--------|------------|
| Wireframe | White brush outline |
| Point Cloud | Sampled surface points |
| Surface | Semi-transparent white faces (greedy-meshed) |
| Target Highlight | Cyan 3D wireframe on the crosshair target block |
| Elevation Grid | Amber 3D horizontal reference grid when height mode ≠ No Limit |
| Bottom-Left Status HUD | Shows active mode (green `●` while dragging), brush size & anchor, height & distance |

```
┌──────────────────────────────┐
│┃ Smooth · Adaptive Smooth ●  │  ← accent bar (green during drag stroke)
│┃ Box  8×8×3 [Bottom]         │
│┃ Y: Y=64  |  Dist: 20        │
└──────────────────────────────┘
```

Previews and HUD are client-only and visible while holding Pushdozer.

<!-- Screenshot placeholder: four preview modes side by side -->

---

## 9. Operation Feedback

| Type | Location | Example |
|------|----------|---------|
| Mode switch | Action bar | "Working mode changed to: Smooth" |
| Height switch | Action bar | "Height mode switched to: Lock (Y=64)" |
| Denied | Action bar | "Target area is busy..." |
| Brush preview | In world | Wireframe/point cloud/surface at target |

---

## 10. Control Settings

```
Options → Controls → Pushdozer
```

| Default | Action |
|---------|--------|
| K | Open config |
| G | Cycle work mode |
| U | Cycle brush shape |
| V | Cycle display mode |
| Ctrl+Z | Undo |
| Ctrl+Y | Redo |
| ↑ / ↓ | Operation distance ±1 |
| Ctrl + Scroll | Brush size ±1 (`+Shift` for ±3) |
| Alt + Scroll | Operation distance ±1 (`+Shift` for ±5) |

<!-- Screenshot placeholder: Pushdozer keybindings in controls -->

---

## Related Docs

- [Config Screen Reference](config-ui.md)
- [Selection Screens](selection-screens.md)
- [Tutorials](workflows.md)
