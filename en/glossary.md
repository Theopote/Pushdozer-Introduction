# Glossary

A reference of common in-game terms and concepts used in Pushdozer.

---

## Core Concepts

| Term | Description |
|------|-------------|
| **Pushdozer** | The terrain editing tool item from the Creative Tools tab; non-stackable |
| **Brush** | The 3D volume affected by one operation, defined by geometry type and size |
| **Work Mode** | The operation type executed on right-click; 11 modes available |
| **Geometry** | The 3D shape of the brush; 8 types (sphere, box, etc.) |
| **Brush Anchor** | Vertical brush alignment relative to aimed block: Center / Bottom / Top |
| **Edge Falloff** | Weight transition curve near brush edges: Hard / Linear / Cosine / Gaussian (used by Flatten, Smooth, and Surface Roughen) |
| **Height** | Vertical reference level for restricting excavate/place/shoreline layers |
| **Operation Distance** | Max raycast reach along your look direction (1–99, default 20) |
| **Preview** | Client-side brush indicator; does not affect actual operations |
| **Block Whitelist** | Blocks allowed to break in Excavate mode; empty by default |
| **Undo / Redo** | Revert or re-apply recent terrain edits; 30 steps per player |

### Interaction requirements

All shortcuts (including `K`) and right-click execution work with the Pushdozer in your main hand or offhand. See [Getting Started · Interaction Requirements](basic.md#interaction-requirements).

---

## Work Modes

| Term | Description |
|------|-------------|
| **Excavate** | Replaces whitelisted blocks inside the brush with air |
| **Place** | Fills the brush with natural terrain blocks |
| **Flatten to Height** | Cuts high terrain and fills low terrain to a target elevation Y in one pass |
| **Smooth** | Reshapes terrain elevation; 4 variants available |
| **Standard Smooth** | Gaussian blur leveling; strong per-stroke change |
| **Adaptive Smooth** | Multi-scale bilateral filter; preserves large landforms |
| **Raise / Lower** | Builds a mound or depression at brush center |
| **Surface Roughen** | Adds Perlin noise elevation variation |
| **Surface Convert** | Replaces surface column blocks by percentage; no height change |
| **Bone Meal** | Applies bone meal effects to plants in the brush |
| **Batch Plant** | Batch-generates vegetation in the brush |
| **Shoreline Process** | Blends surface materials at water edges; optional vegetation |
| **Fluid Fill/Drain** | Fills up to a surface height with water/lava, or drains matching fluids and waterlogged states |
| **Two-Point Ramp** | Builds a graded ramp/path from start A to end B with soft side blending and headroom clearance |
| **Slope Filter (Slope Paint)** | Filters Surface Convert by terrain slope angle (10°–80°) for flat ground vs. steep cliffs |

---

## Surface & Noise

| Term | Description |
|------|-------------|
| **Natural Patches (Patchy)** | Surface convert distribution using seeded noise for coherent clusters |
| **Random Scatter** | Surface convert distribution with independent per-column picks |
| **Artificial Surfaces** | Player-placed or non-natural solid blocks; excluded from convert by default |
| **Roughness Strength** | Peak noise amplitude in roughen mode (1.0 ≈ ±5 blocks) |
| **Smoothing Intensity** | How much terrain is reshaped toward a smooth baseline before noise (0–1) |
| **Noise Frequency** | Detail scale of noise texture; high = fine, low = smooth |
| **Noise Persistence** | Relative weight of multi-layer noise |
| **Noise Octaves** | Number of noise layers stacked |
| **Auto Scale** | Automatically adjusts noise parameters based on brush radius |

---

## Planting & Shoreline

| Term | Description |
|------|-------------|
| **Plant Density** | Fraction of area planted in batch plant mode (10–100%) |
| **Cluster Scale** | Plant clustering vs. spread; higher = more scattered |
| **Biome Adaptive** | Auto-selects tree species or flower group by biome |
| **Shoreline Width** | Horizontal transition distance from water (1–10 blocks) |
| **Vegetation Density** | Fraction of shoreline area planted with vegetation |

---

## Height System

| Term | Description |
|------|-------------|
| **No Limit** | No vertical restriction |
| **Follow Player** | Reference Y tracks player foot level in real time |
| **Lock Once** | Captures foot Y when activated; no longer follows movement |
| **Custom Height** | Manually set Y via slider (−64 to 320) |
| **Reference Height** | The Y value used for excavate/place/shoreline height rules |

---

## Display & UI

| Term | Description |
|------|-------------|
| **Wireframe** | Outline of brush bounds; best performance |
| **Point Cloud** | Sampled surface blocks inside the brush |
| **Surface** | Semi-transparent faces showing brush volume |
| **None** | No preview |
| **Left Config Sidebar** | Non-blurring docked sidebar opened via `K`, with right flyout selectors and inline controls |
| **Status HUD** | Compact bottom-left status card shown while holding Pushdozer (mode, drag dot, undo depth, height, distance; auto-avoids hotbar) |
| **3D Elevation Grid** | Amber horizontal reference grid rendered at the active elevation plane when height ≠ No Limit |
| **Stroke Session** | Holding right-click to drag continuously; merges the whole stroke into one undo step |

---

## Multiplayer

| Term | Description |
|------|-------------|
| **Server Authoritative** | All block changes execute on the server and sync to clients |
| **Region Busy** | Target chunks locked by another edit; operation rejected |
| **Independent Config** | Each player's mode, brush, and height settings are separate |
| **ConfigSyncPayload** | Network packet syncing client config to the server on save |

---

## Configuration File

| Term | Description |
|------|-------------|
| **pushdozer_config.json** | Client/player config: `.minecraft/config/pushdozer_config.json` |
| **pushdozer_server.json** | Server admin config: `config/pushdozer_server.json` (hot-reload via `/pushdozer reload`) |
| **brush** | Config section: geometry, anchor, height, breakable blocks |
| **surface** | Config section: place, smooth, roughen, surface convert & slope filter |
| **planting** | Config section: batch plant parameters |
| **shoreline** | Config section: shoreline process parameters |
| **preview** | Config section: display mode, distance, HUD, and 3D elevation grid |
| **fluid** | Config section: fluid fill/drain operation and type |
| **ramp** | Config section: two-point ramp width, edge blend, clearance, and surface |
