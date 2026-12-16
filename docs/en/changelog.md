# Changelog

This documentation corresponds to Pushdozer mod version **v1.1.2** (Minecraft 1.21.10, Fabric Loader ≥ 0.19.5), aligned with the latest source features and sidebar UI.

Full developer changelog: [GitHub CHANGELOG](https://github.com/Theopote/Pushdozer_Mod/blob/main/CHANGELOG.md).

---

## v1.1.2 (including latest source features)

### Added & Reworked

- **Left-docked config sidebar**: Non-blurring sidebar UI with right-expanding 2-column flyouts and inline mode/shape controls for live 3D brush preview
- **2 new work modes (10 total)**: **Fluid Fill/Drain** and **Two-Point Ramp**
- **Surface Convert Slope Filter (Slope Paint)**: All Slopes / Flat Only / Steep Only with configurable 10°–80° angle threshold
- **Brush Vertical Anchor**: Center / Bottom / Top alignment relative to the aimed block
- **Workflow & visual aids**: Persistent bottom-left **Status HUD**, `Ctrl/Alt + Scroll` quick adjustments, continuous right-click drag stroke undo merging, **3D Elevation Grid**, and cyan **Target Block Highlight**
- **Server admin controls**: Built-in `config/pushdozer_server.json` (max brush radius, min OP level, creative requirement, cooldown, whitelist, disabled modes) and `/pushdozer reload` command
- **11 built-in localizations**

### Changed

- Smooth controls: raise/lower variants show separate slider labels (Raise Strength / Lower Strength)
- Surface convert toggle label clarified (Allow artificial surfaces)
- Target environment: Minecraft 1.21.10, Fabric Loader ≥ 0.19.5, optional ModMenu ≥ 16.0.1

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
| v1.1.2 | Pushdozer 1.1.2 | Current docs; 10 work modes, left-docked sidebar UI, HUD/scroll/stroke merging, `pushdozer_server.json` |
| v1.1.1 | Pushdozer 1.1.1 | 8 UI modes, 4 smooth variants, full selection screen docs |

If the mod updates after this documentation, in-game behavior takes precedence. Check GitHub releases for changes.
