# Changelog

This documentation corresponds to Pushdozer mod version **v1.2.0** (Minecraft 1.21.10, Fabric Loader ≥ 0.19.5).

Full developer changelog: [GitHub CHANGELOG](https://github.com/Theopote/Pushdozer_Mod/blob/main/CHANGELOG.md).

---

## v1.2.0 (2026-12-16)

### Added & Reworked

- **Left-docked config sidebar**: Non-blurring compact sidebar UI (156–192 px wide) with collapsible section headers (state persisted across sessions), workflow-grouped 2-column mode flyout (4 categories), and inline mode/shape controls for live 3D brush preview
- **3 new work modes (11 total)**: **Flatten to Height**, **Fluid Fill/Drain**, and **Two-Point Ramp**
- **Surface Convert Slope Filter (Slope Paint)**: All Slopes / Flat Only / Steep Only with configurable 10°–80° angle threshold
- **Brush Vertical Anchor & Edge Falloff**: Center / Bottom / Top alignment; Hard / Linear / Cosine / Gaussian edge falloff curves for Flatten, Smooth, and Surface Roughen (hidden in other modes)
- **Workflow & visual aids**: Persistent bottom-left **Status HUD** (with server-synced live undo depth `Undo:X/30`, automatic hotbar avoidance, and live ramp distance/ΔY/grade readout), `Ctrl/Alt + Scroll` quick adjustments, **middle-click eyedropper** (material sampling / `Shift`+Middle-click height sampling), continuous right-click drag stroke undo merging, **3D Elevation Grid**, cyan **Target Block Highlight**, and ramp A→B 3D guide line
- **Sidebar & tool polish**: Empty excavate whitelist warning + one-click "Select Common Terrain", live per-mode height semantics line, unified percentage units (with approximate wavelength on noise frequency), per-mode Reset buttons, localized block selection screen status bars; Fluid Fill/Drain supports raw aimed surface Y, aquatic plant clearing, and clean undo across flowing fluid backfill; Two-Point Ramp constrains core strictly to A→B and hides redundant brush geometry preview
- **Server admin controls**: Built-in `config/pushdozer_server.json` (max brush radius, min OP level, creative requirement, cooldown, whitelist, disabled modes) and `/pushdozer reload` command
- **11 built-in localizations**

### Changed

- Target environment: Minecraft 1.21.10, Fabric Loader ≥ 0.19.5, optional ModMenu ≥ 16.0.1

---

## v1.1.2 (2026-10-10)

### Changed

- Smooth controls: raise/lower variants show separate slider labels (Raise Strength / Lower Strength)
- Surface convert toggle label clarified (Allow artificial surfaces)
- Release and documentation updated to 1.1.2

---

## v1.1.1 (2026-07-14)

### Added

- **Surface** display mode: semi-transparent white faces showing brush volume
- Centralized **HandlerRegistry** for terrain tool handlers
- Unit tests for handler registry and undo/redo concurrency

### Changed

- Preview cycle order: **Wireframe → Point Cloud → Surface → None**
- Surface preview uses greedy mesh merging for better performance on large brushes
- Handler registration refactored from static fields to registry pattern

### Fixed

- Invalid Unicode characters in undo manager causing compile errors
- Missing handler interface references

---

## v1.1.0 (2026)

### Added

- **Minecraft 1.21.11** support
- Nested config structure (`brush` / `surface` / `planting` / `shoreline` / `preview`)
- Auto-migration from legacy flat JSON config
- GameTest coverage for undo sync behavior
- Cross-tick scheduling for large batch block operations

### Changed

- Requires **Java 21**
- Requires **Fabric Loader ≥ 0.18.2**

---

## Documentation Versions

| Doc Version | Mod Version | Notes |
|-------------|-------------|-------|
| v1.2.0 | Pushdozer 1.2.0 | Current docs; 11 work modes (including Flatten/Fluid/Ramp), collapsible compact sidebar UI, edge falloff, HUD undo depth, `pushdozer_server.json` |
| v1.1.2 | Pushdozer 1.1.2 | Dynamic smooth slider labels, surface convert wording |
| v1.1.1 | Pushdozer 1.1.1 | 8 UI modes, 4 smooth variants, full selection screen docs |

If the mod updates after this documentation, in-game behavior takes precedence. Check GitHub releases for changes.
