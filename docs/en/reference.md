# Reference Manual

Defaults, system limits, in-game messages, and operation mechanics for Pushdozer. For daily lookup, see [Quick Reference](cheatsheet.md).

---

## Default Configuration

| Setting | Default |
|---------|---------|
| Work Mode | Excavate |
| Brush Geometry | Box 5×5×5 (Anchor: Center; Edge Falloff: Cosine) |
| Display Mode | Wireframe; Status HUD On; 3D Elevation Grid On |
| Max Operation Distance | 20 |
| Height Mode | No Limit |
| Breakable Block Whitelist | **Empty** (must select manually) |
| Smooth Variant | Adaptive |
| Smooth Strength | 0.5 |
| Roughness Strength | 0.5 |
| Base Smoothing | 0.5 |
| Auto Noise Params | On |
| Surface Convert | Grass block 100%, Natural Patches, All Slopes (35°), artificial surfaces off |
| Place Mode | Adaptive Biome |
| Plant Type | Trees, Biome Adaptive |
| Plant Density | 30% |
| Cluster Size | 5% |
| Respect Biomes | On (toggleable in Batch Plant sidebar) |
| Shoreline Type | Adaptive |
| Shoreline Width | 3 blocks |
| Shoreline Vegetation | On, density 10% |
| Fluid Fill/Drain | Fill, Water |
| Two-Point Ramp | Width 5, Edge Blend 2, Clearance 4, Adaptive Biome (Specific defaults to Cobblestone) |

---

## System Limits

| Item | Limit |
|------|-------|
| Brush size | 1–64 per axis/radius (server `maxBrushRadius` can lower this) |
| Operation distance | 1–99 |
| Undo history | 30 steps / player / dimension (drag strokes merge into 1 step) |
| Undo cooldown | 300 ms |
| Surface convert blocks | Max 5 types |
| Surface convert slope angle | 10°–80° (default 35°) |
| Shoreline width | 1–10 blocks |
| Two-Point Ramp | Width 1–25, Edge Blend 0–8, Clearance 0–12, max horizontal length 128 blocks |
| Custom height range | Y = −64 to 320 |
| Smooth / directional strength | 0.1–1.0 (UI 10%–100%) |
| Roughness strength | 0.1–2.0 |
| Plant density | 10–100% |
| Config sidebar (K) | Main hand or offhand (ModMenu also works from title screen) |

---

## Targeting

Pushdozer determines the operation center from your look direction:

1. Raycast from player eye position along look vector
2. Max range = current **Max Operation Distance**
3. **Block hit**: use that block position as brush center
4. **No hit or out of range**: use the farthest reachable point (floored to block coords)

The brush geometry is built around this center, then height filters apply.

---

## Undo & Redo

| Item | Description |
|------|-------------|
| Keys | `Ctrl+Z` undo, `Ctrl+Y` redo |
| History depth | 30 steps per player per dimension |
| Cooldown | Minimum 300 ms between undo/redo |
| New operation | Clears redo stack |
| Validation | Skips positions where current block ≠ recorded state (Fluid Fill/Drain allows flowing fluid backfill so fluid edits undo cleanly) |
| Failure | Shows conflict message if region busy or all positions invalid |
| Multiplayer | Server-side; changes sync to all clients |

---

## In-Game Messages

### Shortcuts & Switching

| Message | Trigger |
|---------|---------|
| Please hold the pushdozer tool to switch modes | `G` without holding tool |
| Working mode changed to: %s | `G` key or UI mode switch |
| Display mode changed to: %s | `V` key or UI display switch |
| Brush shape switched to: %s | `U` key geometry switch |
| Maximum operation distance: %d | `↑`/`↓` or `Alt+Scroll` distance adjust |
| %s size: %s | `Ctrl+Scroll` quick brush resize |

### Height Mode

| Message | Trigger |
|---------|---------|
| Height mode switched to: Follow Player Height | Select Follow Player |
| Height mode switched to: No Height Limit | Select No Limit |
| Height mode switched to: Custom Height (Y=%d) | Select Custom |
| Height mode switched to: Lock to Player Height (Y=%d) | Select Lock Once |

### Operation Denied

| Message | Trigger |
|---------|---------|
| Brush size %d is out of range (%d–%d) | Brush exceeds server `maxBrushRadius` |
| Work mode disabled by server: %s | Mode listed in `pushdozer_server.json` `disabledWorkModes` |
| Pushdozer requires Creative mode on this server | `requireCreativeMode` is true and player is not in Creative |
| You do not have permission to use Pushdozer on this server | Permission level below `minPermissionLevel` |
| You are not on the Pushdozer server whitelist | `whitelistEnabled` is true and player is neither OP ≥ 2 nor in `allowedPlayers` |
| Please wait %ss before using Pushdozer again | Per-player `operationCooldownMs` active |
| Target area is busy. Wait for the current edit to finish | Target chunks locked |
| Undo/redo could not apply: area busy or blocks changed | Undo/redo conflict |
| Surface convert skipped: no valid target blocks | No valid surface convert config |
| Ramp points are too far apart (max %d blocks) | Two-Point Ramp horizontal span exceeds 128 blocks |

### Config Save

| Message | Trigger |
|---------|---------|
| Configuration saved | Save succeeded |
| Failed to save configuration | Write failed |

---

## Mode Behavior Summary

### Excavate

- Only breaks whitelisted blocks
- Skips: air, unbreakable blocks (hardness < 0), ignored blocks (water, lava, air by default)
- Height filter: see [Height System](height.md)

### Place

- Replaces air and soft replaceable blocks
- Adaptive mode picks blocks by biome (e.g., stone near lava, sandstone near sand)
- Height filter: see [Height System](height.md)

### Smooth

- Dispatches by variant (Gaussian / bilateral / directional mound or depression)
- Modifies elevation only; surface block types may change with height

### Surface Roughen

- Reshapes toward smooth baseline first, then adds noise
- Strength 1.0 ≈ ±5 block peaks (before material modifiers)

### Surface Convert

- Replaces surface column blocks only; no Y change
- Patchy: seeded Perlin noise for material clusters
- Scatter: independent random per column
- Containers and block entities always protected

### Bone Meal

- Applies bone meal to eligible plants in brush
- Changes tracked for undo

### Batch Plant

- Generates plants by density and cluster parameters
- Tree mode uses Minecraft tree generator
- Empty custom list falls back to defaults

### Shoreline Process

- Detects water edges in brush, blends materials inland
- **No elevation change** — surface blocks only
- Presets adapt to biome (e.g., red sand in deserts, snow in snowy biomes)
- Adaptive type auto-selects best preset

### Fluid Fill/Drain

- **Fill**: fills air and replaceable blocks at `Y ≤ surfaceY` inside the brush with Water or Lava (Water also waterlogs waterloggable blocks); `surfaceY` follows Height Config or aimed block Y when No Limit
- **Drain**: clears all matching fluid inside the brush (Water also clears waterlogged states and bubble columns)

### Two-Point Ramp

- 1st right-click sets start A, 2nd right-click sets end B to build a graded ramp; Sneak + right-click clears start A
- Max horizontal length 128 blocks; fills downward up to 24 blocks to solid support; carves headroom above core

---

## Interaction Requirements

All shortcuts, scroll adjustments, and right-click execution work when Pushdozer is in your main hand or offhand.

## Complete Key Bindings & Scroll Shortcuts

| Key | Action | Hold requirement |
|-----|--------|------------------|
| `K` | Open/close left config sidebar | Main or offhand |
| `G` | Cycle work modes (11 modes) | Main or offhand |
| `U` | Cycle brush geometries (8 shapes) | Main or offhand |
| `V` | Cycle display modes | Main or offhand |
| `↑` / `↓` | Adjust operation distance (±1) | Main or offhand |
| `Ctrl + Scroll` | Quick-adjust brush size (±1; `+Shift` for ±3) | Main or offhand |
| `Alt + Scroll` | Quick-adjust operation distance (±1; `+Shift` for ±5) | Main or offhand |
| `Ctrl+Z` | Undo (drag strokes merge) | Main or offhand |
| `Ctrl+Y` | Redo | Main or offhand |
| **Right-click** | Execute current mode / hold-drag stroke | Main or offhand |
| **Sneak + Right-click** | Two-Point Ramp: clear start point | Main or offhand |
| **Middle-click** | Material eyedropper (Place / Ramp / Surface Convert / Excavate whitelist) | Main or offhand |
| **`Shift` + Middle-click** | Height eyedropper: sample aimed block Y as Custom Height | Main or offhand |

## Admin Commands

| Command | Permission | Description |
|---------|------------|-------------|
| `/pushdozer reload` | OP ≥ 2 | Hot-reloads `config/pushdozer_server.json` and reports active limits |

> Rebind under **Options → Controls → Pushdozer**.

---

## Obtaining the Tool

1. Enter **Creative mode**
2. Open inventory, switch to **Tools** tab
3. Find the **Pushdozer** item
4. Non-stackable

ModMenu provides quick access to mod info and the config screen.

---

## Related Docs

| Topic | Document |
|-------|----------|
| One-page cheat sheet | [Quick Reference](cheatsheet.md) |
| How to tune parameters | [Parameter Tuning](tuning.md) |
| UI layout | [Visual UI Guide](visual-guide.md) |
| JSON examples | [Configuration](configuration.md) |
