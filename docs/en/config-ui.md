# Configuration Screen Reference

Press `K` to open the **Pushdozer Configuration** sidebar while holding the Pushdozer in your **main hand or offhand**. Also available via **ModMenu** (optional [ModMenu](https://modrinth.com/mod/modmenu) ≥ 16.0.1; works without holding the tool from the title screen, while in-world access requires holding the tool in either hand).

### ModMenu Entry

1. Main menu → **Mods**
2. Find **Pushdozer** → click the config button
3. Opens the same left-docked configuration sidebar as `K`

---

## Sidebar Layout

The configuration screen docks to the left edge of the screen (**does not pause the game or blur the 3D world**) with a compact layout (156–192 px wide), keeping the center viewport clear so you can inspect the live brush preview as you adjust parameters. Click any section header to **collapse or expand** its card (collapse state persists across sessions). When content exceeds the window height, scroll with the mouse wheel or the sidebar scrollbar.

Five collapsible scrollable sections from top to bottom plus a pinned footer:

| # | Section | Interaction | Description |
|---|---------|-------------|-------------|
| 1 | **Work Mode** | Opens a 2-column flyout grouped into 4 workflow categories | Pick one of 11 work modes; all parameters for the active mode appear **inline** below |
| 2 | **Brush Shape** | Opens a 2-column flyout to the right | Pick one of 8 geometries; inline dimension sliders (1–64), **Brush Anchor** (Center / Bottom / Top), and **Edge Falloff** (in Smooth / Surface Roughen / Flatten) appear below |
| 3 | **Height Config** | Opens a 2-column flyout to the right | Pick one of 4 height modes; inline custom Y slider or re-lock button plus **Elevation Grid** toggle |
| 4 | **Display Mode** | Inline 2×2 radio grid | One-click preview toggle: None / Wireframe / Point Cloud / Surface (also `V`) |
| 5 | **Maximum Operation Distance** | Inline slider + toggle | Max distance slider (1–99, default 20; `↑`/`↓` also works while open) and **Status HUD** toggle |
| Footer | **Save and Close** | Pinned to sidebar bottom | Saves locally and syncs to the server |

> **Closing**: Pressing `Esc` closes an open flyout first, then closes the sidebar. Pressing `K` again after 150 ms also closes the sidebar. Closing always saves the configuration.

---

## 1. Work Mode Section

Click the **Work Mode** trigger button to open the 2-column flyout organized into **4 workflow groups**:

- **Terrain Shaping**: Excavate, Place, Flatten to Height, Smooth
- **Surface & Texture**: Surface Roughen, Surface Convert, Shoreline Material Transition
- **Vegetation**: Batch Plant, Bone Meal
- **Fluids & Engineering**: Fluid Fill/Drain, Two-Point Ramp

The `G` key cycles all **11 modes** in order:

**Excavate → Place → Smooth → Surface Roughen → Surface Convert → Bone Meal → Batch Plant → Shoreline Process → Fluid Fill/Drain → Two-Point Ramp → Flatten to Height**

> Legacy standalone Smooth Raise, Smooth Lower, and Adaptive Smooth are merged into **Smooth** mode variants; old configs migrate automatically.

### Excavate Mode

| Control | Description |
|---------|-------------|
| **Select Blocks to Destroy** | Opens multi-select block screen (shows selected count when non-empty; see [Selection Screens](selection-screens.md)) |
| Empty warning + **Select Common Terrain** | Shown when the whitelist is empty; one click adds 18 common natural terrain blocks (dirt, grass, stone, deepslate, sand, gravel, etc.) |

### Place Mode

| Control | Description |
|---------|-------------|
| **Adaptive Biome / Specific Block** | Side-by-side radio buttons (selected item shows ☑ and highlight border) |
| Block icon + **[Block Name]** | Shown only when **Specific Block** is active; opens the terrain block picker |

### Smooth

| Control | Description |
|---------|-------------|
| **Standard Smooth / Adaptive Smooth / Smooth Raise / Smooth Lower** | 2×2 radio grid (hover for algorithm tooltips) |
| **Strength slider** | 10%–100% (0.1–1.0); label adapts by variant: Standard/Adaptive → Smooth Strength; Raise → Raise Strength; Lower → Lower Strength |
| **Edge Blend** slider | 0%–100% (default 65%); shown for **Smooth Raise / Smooth Lower** to control blending with surrounding terrain |
| **Reset** button | Restores Smooth defaults |

### Surface Roughen

| Control | Range | Description |
|---------|-------|-------------|
| **Roughness Strength** slider | 10%–200% | Peak noise amplitude (100% ≈ ±5 blocks before material modifiers) |
| **Base Smoothing** slider | 0%–100% | Pre-noise blend toward a smoothed baseline |
| **Auto Noise Params** toggle | On / Off | Default on; turn off to reveal the 3 advanced noise sliders below |
| **Noise Seed** button | 6-hex code | Shows current seed; click to reroll the noise pattern |
| **Noise Frequency** slider | 0.010–0.150 (with ~wavelength in blocks) | Visible only when Auto Noise Params is off |
| **Noise Persistence** slider | 10%–90% (0.1–0.9) | Same (UI slider range; manual JSON edits clamp to 0.05–0.95) |
| **Noise Octaves** slider | 1–6 | Same |
| **Reset** button | — | Restores all Surface Roughen parameters to defaults |

### Surface Convert

| Control | Description |
|---------|-------------|
| Block rows (up to 5) | Each row: block icon (hover for name) + remove button `×` (when 2+ blocks) + percentage slider (auto-rebalances to 100%) |
| **Distribution** cycle button | Natural patches / Random scatter |
| **Slope Filter** cycle button | All Slopes / Flat Only / Steep Only |
| **Slope Angle** slider | 10°–80° (default 35°; shown when Slope Filter is not All Slopes) |
| **Subsurface Depth** slider | 0–16 blocks (default 3); maximum depth below surface allowed for conversion |
| **Allow artificial surfaces** toggle | On / Off (containers and block entities always stay protected) |
| **Add Block** / **Split Evenly** | 1 block shows Add Block; 2–4 blocks show both side by side; 5 blocks shows Split Evenly only |
| **Reset** button | Restores Surface Convert defaults |

### Bone Meal

| Control | Description |
|---------|-------------|
| Info label | "Bone meal mode does not require configuration for now" |

### Batch Plant

| Control | Description |
|---------|-------------|
| **Plant Type** cycle button | Trees / Flowers / Grass / Custom (Grass has no extra controls) |
| **Tree Species** cycle button | Shown for Trees: Oak, Spruce, Birch, Jungle, Acacia, Dark Oak, Biome Adaptive |
| **Flower Group** cycle button | Shown for Flowers: Plains Flowers, Forest Flowers, All Flowers, Biome Adaptive |
| **Select Plant Types** button | Shown for Custom; opens multi-select plant screen |
| **Plant Density** slider | 10–100% (slider shows 0–100%; values below 10% clamp on save) |
| **Cluster Size** slider | 0–100%, controls how tightly plants cluster |
| **Respect Biomes** toggle | On / Off (default On); restricts planting to biome-appropriate species |
| **Reset** button | Restores Batch Plant defaults |

### Shoreline Material Transition

| Control | Description |
|---------|-------------|
| **Shoreline Type** cycle button | Beach / Embankment / Adaptive / Muddy / Rocky / Custom |
| **Shoreline Width** slider | 1–10 blocks |
| **Enable Plant Vegetation** toggle | Shown for non-Custom types |
| **Select Blocks / Select Plants** buttons | Shown side by side for Custom type only |
| **Vegetation Density** slider | 0–100%; always shown for Custom, or when vegetation is enabled |
| **Operate Above Height / Operate Below Height** checkboxes | Mutually exclusive; requires a non–No Limit height mode (disabled with tooltip otherwise) |
| **Reset** button | Restores Shoreline defaults |

### Fluid Fill/Drain

| Control | Description |
|---------|-------------|
| **Fill / Drain** | Side-by-side radio buttons |
| **Water / Lava** | Side-by-side radio buttons |
| Info label | "Surface Y follows Height Config (or aim Y)" |

### Two-Point Ramp

| Control | Range | Description |
|---------|-------|-------------|
| **Ramp Width** slider | 1–25 blocks | Flat core width of the ramp or path (default 5) |
| **Edge Blend** slider | 0–8 blocks | Cosine-blended side transition width into surrounding terrain (default 2) |
| **Clearance** slider | 0–12 blocks | Headroom height carved clear above the ramp surface (default 4) |
| **Adaptive Biome / Specific Block** | Radio | Choose surface material for the ramp core |
| Block icon + **[Block Name]** | — | Shown when Specific Block is active (default Cobblestone); opens terrain block picker |
| Info label | — | "Right-click A -> B; Sneak+click to reset" |
| **Reset** button | — | Restores Two-Point Ramp defaults |

### Flatten to Height

| Control | Description |
|---------|-------------|
| Info label | "Cuts & fills to target height (or aimed Y)"; configure target Y in **Height Config** and transition curve via **Edge Falloff** in **Brush Shape** |

---

## 2. Brush Shape Section

Click the **Brush Shape** trigger button to open the 2-column flyout. The `U` key cycles all **8 geometries**:

**Sphere → Box → Octahedron → Cylinder → Cone → Ellipsoid → Tetrahedron → Triangular Prism**

### Inline Geometry Dimension Sliders (all 1–64)

| Geometry | Inline Sliders | Config Fields |
|----------|----------------|---------------|
| Sphere | Radius | `sphereRadius` |
| Box | Length, Width, Height | `length`, `width`, `boxHeight` |
| Octahedron | Radius | `octahedronRadius` |
| Cylinder | Radius, Height | `cylinderRadius`, `cylinderHeight` |
| Cone | Radius, Height | `coneRadius`, `coneHeight` |
| Ellipsoid | X Radius, Z Radius, Y Radius | `length`, `width`, `ellipsoidHeight` |
| Tetrahedron | Edge Length | `tetrahedronEdgeLength` |
| Triangular Prism | Side Length, Height | `triangularPrismSideLength`, `triangularPrismHeight` |

### Brush Anchor (3-way selector)

Directly below the dimension sliders, choose how the brush aligns vertically relative to the aimed block:

| Anchor | Enum | Description |
|--------|------|-------------|
| **Center** | `CENTER` | Default; brush centered on the aimed block |
| **Bottom** | `BOTTOM` | Brush bottom sits on the aimed Y (great for building up from ground) |
| **Top** | `TOP` | Brush top aligns with the aimed Y (great for digging down) |

### Edge Falloff

Shown below the anchor row **only** when the active work mode supports edge weight blending (**Smooth**, **Surface Roughen**, **Flatten to Height**); hidden in other modes to keep the sidebar clean. Click to cycle 4 curves:

| Curve | Enum | Effect |
|-------|------|--------|
| **Hard** | `HARD` | Constant weight 1 across the brush; crisp flat cuts |
| **Linear** | `LINEAR` | Linearly tapers from center to edge |
| **Cosine** | `COSINE` | Default; smooth S-curve blend into surrounding terrain |
| **Gaussian** | `GAUSSIAN` | Concentrated center with a soft, gradual outer fade |

---

## 3. Height Config Section

Click the height trigger button to open the 2-column flyout:

| Mode | Inline Controls |
|------|-----------------|
| **No Height Limit** | None |
| **Follow Player** | **Elevation Grid** toggle |
| **Lock Current Y** | Trigger shows `(Y=xxx)`; inline **Lock Current Y** re-lock button + **Elevation Grid** toggle |
| **Custom Height** | **Height slider** (Y = −64 to 320) + **Elevation Grid** toggle |

The bottom of the section renders a **live per-mode height semantic hint** (e.g., "Active mode: excavate Y ≥ 65", "Active mode: place Y ≤ 64", "Active mode: flatten to Y = 64", "Active mode: fluid surface Y = 64", or "Active mode: height limit not used") that updates immediately when you drag the slider or switch modes. Switching height mode also shows an action-bar toast.

---

## 4. Display Mode Section

Inline **2×2 radio grid** for instant one-click preview switching (selected item highlighted with ☑ and gold border):

- **None** / **Wireframe** / **Point Cloud** / **Surface**

Changes take effect and save immediately with an action-bar toast.

---

## 5. Maximum Operation Distance & Status HUD Section

| Control | Range / Options | Description |
|---------|-----------------|-------------|
| **Maximum Operation Distance** slider | 1–99 (default 20) | Drag or press `↑`/`↓` while the sidebar is open |
| **Status HUD** toggle | On / Off (default On) | Toggles the compact bottom-left status HUD while holding Pushdozer |

---

## Save & Sync Behavior

- **Discrete controls** (mode, brush shape, anchor, height mode, display mode, toggles, reset, picker confirmation): write immediately to `config/pushdozer_config.json` and sync to the server.
- **Sliders**: update in-memory config and live 3D brush preview immediately; written to disk and synced when clicking **Save and Close** or closing via `Esc` / `K`.
- In multiplayer, config syncs to your own server-side copy via `ConfigSyncPayload` and is **never broadcast to other players**.
