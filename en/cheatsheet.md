# Quick Reference

One-page cheat sheet for Pushdozer. Full parameters, in-game messages, and mechanics: [Reference Manual](reference.md).

---

## Interaction Requirements

All shortcuts (including `K`) work when the Pushdozer is in your main hand or offhand.

## Key Bindings & Scroll Shortcuts

| Key | Action |
|-----|--------|
| `K` | Left config sidebar |
| `G` | Cycle work mode (11 modes) |
| `U` | Cycle brush shape (8 shapes) |
| `V` | Cycle display mode |
| `↑`/`↓` | Distance ±1 |
| `Ctrl + Scroll` | Brush size ±1 (`+Shift` for ±3) |
| `Alt + Scroll` | Distance ±1 (`+Shift` for ±5) |
| `Ctrl+Z` | Undo (30 steps; drag strokes merge) |
| `Ctrl+Y` | Redo |
| **Right-click** | Execute / hold-drag stroke (main or offhand) |
| **Sneak + Right-click** | Two-Point Ramp: clear start point |
| **Middle-click** | Material eyedropper (Place / Ramp / Surface Convert / Excavate) |
| **`Shift` + Middle-click** | Height eyedropper: set aimed block Y as Custom Height |

---

## Work Modes (G cycle, 11 modes)

| # | Mode | One-liner |
|---|------|-----------|
| 1 | Excavate | Clear whitelisted blocks |
| 2 | Place | Fill natural blocks |
| 3 | Smooth | 4 variants reshape height |
| 4 | Surface Roughen | Add noise variation |
| 5 | Surface Convert | Mix materials by % & slope |
| 6 | Bone Meal | Grow plants |
| 7 | Batch Plant | Batch vegetation |
| 8 | Shoreline | Water-edge material blend |
| 9 | Fluid Fill/Drain | Fill or drain water/lava |
| 10 | Two-Point Ramp | Graded ramp/path between two points |
| 11 | Flatten to Height | Cut & fill to target Y in one pass |

---

## Brush Shapes (U cycle)

Sphere → Box → Octahedron → Cylinder → Cone → Ellipsoid → Tetrahedron → Triangular Prism

Size: **1–64** · Anchor: **Center / Bottom / Top** · Edge Falloff (Smooth/Roughen/Flatten): **Hard / Linear / Cosine / Gaussian**

---

## Display Modes (V cycle)

Wireframe → Point Cloud → Surface → None

---

## Height Quick Reference

| Mode | Excavate | Place | Flatten Target / Fluid Fill Surface |
|------|----------|-------|-------------------------------------|
| No Limit | Any | Any | Aimed block Y |
| Follow Player | Y ≥ foot Y | Y ≤ foot Y−1 | foot Y−1 |
| Lock/Custom | Y ≥ lock+1 | Y ≤ lock | lock Y |

---

## Smooth Variants

| Variant | Use | Strength |
|---------|-----|----------|
| Standard | Large leveling | 0.5–0.8 |
| Adaptive | Preserve landforms | 0.3–0.5 |
| Raise | Local bump | 0.3–0.6 |
| Lower | Local dip | 0.3–0.6 |

---

## Key Defaults

| Item | Value |
|------|-------|
| Mode | Excavate |
| Geometry | Box 5³ (Anchor: Center; Falloff: Cosine) |
| Display | Wireframe (HUD on, 3D elevation grid on) |
| Distance | 20 |
| Height | No Limit |
| Excavate whitelist | **Empty** |
| Smooth | Adaptive 0.5 |
| Surface Convert | Grass Block 100%, Patchy, All Slopes (35°) |
| Shoreline | Adaptive, width 3 |
| Fluid Fill/Drain | Fill, Water |
| Two-Point Ramp | Width 5, Edge Blend 2, Clearance 4 |

---

## Quick Troubleshooting

| Issue | Fix |
|-------|-----|
| Excavate no effect | Select breakable blocks |
| No preview | Display ≠ None, hold tool |
| Undo fails | Wait 300ms; check region busy |
| Multiplayer blocked | Check `pushdozer_server.json` (OP/whitelist/cooldown/disabled modes/radius); read action bar |

---

## Doc Index

| Need | Doc |
|------|-----|
| Getting started | [basic.md](basic.md) |
| Tutorials | [workflows.md](workflows.md) |
| Tuning | [tuning.md](tuning.md) |
| UI layout | [visual-guide.md](visual-guide.md) |
| Terms | [glossary.md](glossary.md) |
| Full reference | [reference.md](reference.md) |
