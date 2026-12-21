# Getting Started

> Quick lookup for keys and defaults: [Quick Reference](cheatsheet.md)

## Requirements

| Component | Version |
|-----------|---------|
| Minecraft | 1.21.10 |
| Fabric Loader | ≥ 0.19.5 |
| Fabric API | Matching 1.21.10 build (e.g. 0.138.4+1.21.10) |
| Java | 21+ (Java 21 required at runtime) |
| Optional | ModMenu (≥ 16.0.1, quick config button and links in mod list) |

### Installation

1. Install the [Fabric mod loader](https://fabricmc.net/use/)
2. Download and install [Fabric API](https://modrinth.com/mod/fabric-api)
3. Download Pushdozer **v1.2.0** from [Modrinth](https://modrinth.com/mod/pushdozer) (recommended) or [GitHub Releases](https://github.com/Theopote/Pushdozer_Mod/releases)
4. Place the JAR file in your `.minecraft/mods` folder
5. Launch the game (client or dedicated server)

> **Note**: Download the official release from Modrinth or GitHub Releases; do not use outdated JARs from unofficial sources.

## First Use

1. Enter Creative mode and find the **Pushdozer** tool in the **Tools** item group
2. Place it in your hotbar and hold it
3. Press `K` to open the configuration screen (rebindable under **Options → Controls → Pushdozer**)
4. Choose a work mode, brush geometry, and parameters
5. **Right-click** the target location to execute

## Config Screen Overview

Press `K` to open the **left-docked sidebar** configuration screen (does not pause the game or blur the 3D world, so you can inspect the live brush preview). Five scrollable sections from top to bottom:

| Section | Description |
|---------|-------------|
| **Work Mode** | Opens a right flyout (grouped into 4 workflow categories) to pick from 11 modes, with all parameters for the active mode inline below |
| **Brush Shape** | Opens a right flyout to pick from 8 geometries, with inline size sliders (1–64), **Brush Anchor** (Center / Bottom / Top), and **Edge Falloff** curves for Smooth, Surface Roughen, and Flatten |
| **Height Config** | Choose one of 4 height modes, adjust custom Y or re-lock, and toggle the **3D Elevation Grid** |
| **Display Mode** | Inline 2×2 grid for one-click preview switching (None / Wireframe / Point Cloud / Surface) |
| **Maximum Operation Distance** | Distance slider (1–99, default 20) and bottom-left **Status HUD** toggle |
| **Save and Close** | Pinned to the sidebar footer; saves locally and syncs to the server |

You can also open the config screen from ModMenu (works without holding the tool on the main menu; in-world requires holding Pushdozer in either hand).

## Interaction Requirements

Hold the Pushdozer in your **main hand or offhand** to use all shortcuts, scroll-wheel quick adjustments, and the bottom-left Status HUD, including `K` for the config screen. From the title screen, ModMenu also opens the config screen without holding the tool.

| Action | Main hand | Offhand |
|--------|-----------|---------|
| Shortcuts (K/G/U/V/↑↓/Ctrl+Z/Y) | ✓ | ✓ |
| Quick scroll adjustments (Ctrl/Alt + Scroll) | ✓ | ✓ |
| Right-click to execute / hold-drag stroke | ✓ | ✓ |

## Default Key Bindings & Scroll Shortcuts

Shortcuts and scroll adjustments respond when Pushdozer is in your main hand or offhand. Rebind keys under **Options → Controls → Pushdozer**.

| Key | Action |
|-----|--------|
| `K` | Open/close left config sidebar |
| `G` | Cycle work modes (11 modes) |
| `U` | Cycle brush geometries (8 types) |
| `V` | Cycle display modes (Wireframe → Point Cloud → Surface → None → …) |
| `Ctrl+Z` | Undo last operation (a continuous right-click drag merges into one step) |
| `Ctrl+Y` | Redo operation |
| `↑` / `↓` | Increase / decrease max operation distance (±1; also works inside the config sidebar) |
| `Ctrl + Scroll` | Quick-adjust current brush dimensions (±1; hold `Shift` for ±3) |
| `Alt + Scroll` | Quick-adjust max operation distance (±1; hold `Shift` for ±5) |
| **Middle-click** | Material eyedropper: sample aimed block for active mode (Place / Ramp / Surface Convert / Excavate whitelist) |
| **`Shift` + Middle-click** | Height eyedropper: set aimed block's Y coordinate as Custom Height |

> **Tip**: Right-click is the only way to execute operations. Holding right-click and dragging automatically merges the entire stroke into **one undo step** (the Status HUD shows a green `●` indicator). Shortcuts and scroll adjustments only change settings.

## 5-Minute Quick Start

Follow this single flow for your first terrain edit:

| Step | Action |
|------|--------|
| 1. Get the tool | Creative mode → **Tools** group → **Pushdozer** |
| 2. Open config | Hold in main hand or offhand, press `K` to open the left sidebar |
| 3. Choose mode | In **Work Mode**, select **Excavate Mode** → click **Select Common Terrain** (or **Select Blocks to Destroy** to customize) |
| 4. Set brush | In **Brush Shape**, pick **Box** ~8×8×3; in **Height Config**, pick **Lock Current Y** |
| 5. Preview | **Wireframe** is on by default (press `V` to cycle); move your view to see brush bounds, cyan target highlight, and the 3D elevation grid |
| 6. Execute | **Right-click** (or hold and drag) over the ground — blocks are cleared |
| 7. Undo | Press `Ctrl+Z` to undo; tweak size with `Ctrl + Scroll` and retry |

Then explore:

- **Place** mode to fill depressions → [Work Modes · Place](modes.md#place-mode)
- **Fluid Fill/Drain** to flood lakes or drain water/lava → [Work Modes · Fluid Fill/Drain](modes.md#fluid-filldrain)
- **Two-Point Ramp** to carve sloped roads between two points → [Work Modes · Two-Point Ramp](modes.md#two-point-ramp)
- **Batch Plant** for forests or **Shoreline Process** for beaches → [Tutorials](workflows.md) & [Shoreline Presets](shoreline.md)

More scenarios: [Tutorials](workflows.md).
