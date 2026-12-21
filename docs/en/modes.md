# Work Modes

Pushdozer provides **11** player-facing work modes. Press `G` to cycle. Clicking the mode button in the left config sidebar opens a flyout organized into **4 workflow groups**, and selecting a mode displays all of its parameters **inline** right below.

> **Execution**: Hold Pushdozer in your main hand or offhand and **right-click** the target (or hold right-click and drag to merge the whole stroke into one undo step). Shortcuts and scroll adjustments only change settings.

## Player overview

| Mode | Changes height | Changes materials | Spawns vegetation | Typical use |
|------|:--------------:|:-----------------:|:-----------------:|-------------|
| Excavate | — | Removes blocks | — | Clear, dig, level |
| Place | Optional fill | Yes | — | Fill holes, surface |
| **Flatten to Height** | Yes (cut & fill) | Fills with natural blocks | — | Level sites to a target Y in one pass |
| Smooth (4 variants) | Yes | May rebuild surface | — | Level, raise/lower |
| Surface Roughen | Yes | May rebuild surface | — | Naturalize flat terrain |
| Surface Convert | No | Yes (with slope filter) | — | Mix materials, cliff/flat layering |
| Bone Meal | Depends on growth | Depends on result | Can promote | Fertilize crops/plants |
| Batch Plant | — | — | Yes | Forests, vegetation |
| Shoreline Process | Usually no | Yes | Optional | Naturalize shores |
| **Fluid Fill/Drain** | No | Adds/removes fluids | — | Flood lakes/rivers, drain water/lava |
| **Two-Point Ramp** | Yes | Yes | — | Build graded ramps and paths from A to B |

**G cycle order**: Excavate → Place → Smooth → Surface Roughen → Surface Convert → Bone Meal → Batch Plant → Shoreline Process → Fluid Fill/Drain → Two-Point Ramp → Flatten to Height

---

## Excavate

**What it does**: Removes blocks in the brush volume, replacing them with air.

### How to use

1. Select **Excavate**
2. If the whitelist is empty, click **Select Common Terrain** (or **Select Blocks to Destroy** to customize; you can also **middle-click** blocks in-world to add them to the whitelist)
3. Choose brush shape and size; set height mode (optional)
4. Right-click the target

### Height limits

| Height mode | Excavation range |
|-------------|------------------|
| No Limit | Any Y |
| Follow Player | Y ≥ foot level |
| Lock / Custom | Y ≥ lockedHeight + 1 |

Blocks outside the range are **silently skipped**—no chat message.

### Common mistakes

- **Whitelist defaults to empty**—nothing breaks until you select breakable blocks
- Unbreakable blocks (hardness &lt; 0, e.g. bedrock) are always skipped
- Blocks on the **ignore list** are never broken
- Air is not "excavated"

### Recommended settings

| Scenario | Brush | Height |
|----------|-------|--------|
| Level foundation | Box 10×10×3 | Lock Player Height |
| Horizontal tunnel | Box 4×4×4 | No Limit |
| Clear surface vegetation | Small sphere | Follow Player |

---

## Place

**What it does**: Fills air and replaceable soft blocks with natural blocks in the brush volume.

### How to use

1. Select **Place**
2. Choose **Adaptive Biome** or **Select natural block**
3. Right-click the target area

### Place modes

| Mode | Description |
|------|-------------|
| **Adaptive Biome** | Auto-selects blocks from biome/context (e.g. stone near lava, sandstone near sand) |
| **Natural Block** | Manually specified natural block |

### Height limits

| Height mode | Placement range |
|-------------|-----------------|
| No Limit | Any Y |
| Follow Player | Y ≤ foot level − 1 |
| Lock / Custom | Y ≤ lockedHeight |

### Common mistakes

- Place does not replace solid blocks (except blocks in replacement rules, e.g. decorative plants)
- Height limits are opposite to Excavate: place **below**, excavate **above**

### Recommended settings

| Scenario | Mode | Height |
|----------|------|--------|
| Quick surface | Adaptive Biome | Lock Player Height |
| Artificial platform | Specific natural block | Lock / Custom |

---

## Flatten to Height

**What it does**: Cuts columns above the target elevation and fills columns below it in a single pass, eliminating the need to stitch separate Excavate and Place strokes together.

### How to use

1. Select **Flatten to Height** in the left config sidebar
2. Set the target elevation under **Height Config** (e.g. **Lock Current Y** or **Custom Height**, or **`Shift` + Middle-click** a reference block in-world; in **No Limit** mode it uses the aimed block's Y)
3. Under **Brush Shape**, pick an **Edge Falloff** curve: **Hard** for a crisp flat terrace, or **Linear / Cosine / Gaussian** to blend smoothly into surrounding terrain
4. Right-click (or hold and drag) over the target area

### Target elevation rules

| Height mode | Target elevation Y |
|-------------|--------------------|
| No Limit | Aimed block Y |
| Follow Player | Player foot `Y − 1` |
| Lock / Custom | `lockedHeight` |

### Recommended settings

| Scenario | Edge Falloff | Height |
|----------|--------------|--------|
| Crisp building terrace | Hard | Custom or Lock |
| Blended plaza / clearing | Cosine (default) or Gaussian | Lock Current Y |

---

## Smooth

**What it does**: Reshapes terrain height in the brush; surface blocks may rebuild as height changes.

### How to use

1. Select **Smooth**, click **Config**
2. Choose one of 4 variants
3. Adjust strength
4. Right-click; repeat to refine

### Four variants

| Variant | Algorithm | Best for |
|---------|-----------|----------|
| **Standard** | Spatial Gaussian blur, larger per-pass change | Large-scale leveling |
| **Adaptive** | Multi-scale bilateral filter, preserves large contours | Mountain softening, denoising |
| **Raise** | Gaussian bump at brush center | Local elevation, small hills |
| **Lower** | Depression at brush center | Local lowering, hollows |

Hover variant buttons for detailed tooltips.

### Strength parameters

| Parameter | Range | Variants |
|-----------|-------|----------|
| Smooth strength | 0.1–1.0 | Standard, Adaptive |
| Raise/Lower depth | 0.1–1.0 | Raise, Lower |

### Height limits

Follows general height filtering (see [Height System](height.md)).

### Common mistakes

- Standard smooth changes more per pass than Adaptive—large areas may alter overall shape
- Raise/Lower are directional, not uniform elevation across the whole brush

### Recommended settings

| Scenario | Variant | Strength |
|----------|---------|----------|
| Building site leveling | Standard | 0.5–0.8 |
| Denoise while preserving mountains | Adaptive | 0.3–0.5 |
| Small hill | Raise | 0.3–0.6 |
| Small hollow | Lower | 0.3–0.6 |

---

## Surface Roughen

**What it does**: Reshapes toward a smooth baseline, then adds Perlin noise for natural micro-relief.

### How to use

1. Select **Surface Roughen**, click **Config**
2. Adjust roughness and reshape strength
3. Right-click

### Parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| **Roughness strength** | 0.1–2.0 | Noise peak; 1.0 ≈ ±5 blocks (material modifiers apply) |
| **Smoothing intensity** | 0.1–1.0 | How much to reshape toward smooth baseline before noise |
| **Auto scale** | On/Off | Default on; scales noise to brush radius |

When **Auto scale** is off, adjust noise frequency, persistence, and octaves manually. **Reset** restores defaults.

### Height limits

Follows general height filtering.

### Common mistakes

- Unlike Smooth: Surface Roughen **adds** noise intentionally
- High roughness on large brushes can produce dramatic terrain

### Recommended settings

| Scenario | Roughness | Reshape |
|----------|-----------|---------|
| Subtle naturalization | 0.3–0.5 | 0.3 |
| Pronounced relief | 0.7–1.0 | 0.5 |

---

## Surface Convert

**What it does**: Replaces surface column blocks by configured percentages—**no Y change**.

### How to use

1. Select **Surface Convert**, click **Config**
2. Add up to 5 blocks with percentages
3. Choose distribution mode
4. Right-click

### Blocks, distribution & slope filter

| Option | Description |
|--------|-------------|
| Block list | Up to 5 types with percentages; default Grass Block 100%; sliders auto-rebalance to 100% |
| **Natural patches** | Fixed-seed Perlin noise for coherent patches |
| **Random scatter** | Independent random per column |
| **Slope Filter (Slope Paint)** | **All Slopes** (default) / **Flat Only** (≤ angle) / **Steep Only** (≥ angle) for natural grass-on-flats and stone-on-cliffs layering |
| **Slope Angle** | 10°–80° (default 35°; 45° is a 1:1 slope), shown when Slope Filter is not All Slopes |
| **Subsurface Depth** | 0–16 blocks (default 3); maximum depth below surface allowed for conversion |
| **Allow artificial surfaces** | Off by default; containers and block entities always protected |

### Height limits

Follows general height filtering; only surface columns are replaced.

### Common mistakes

- Skipped with message if no valid target blocks configured
- Does not excavate or fill—only swaps materials

### Recommended settings

| Scenario | Blocks | Distribution |
|----------|--------|--------------|
| Patchy grass | Grass 60% + dirt 40% | Natural Patches |
| Even mix | Multiple blocks equal share | Scatter |

---

## Bone Meal

**What it does**: Applies bone meal to eligible plants in the brush volume.

### How to use

1. Select **Bone Meal** (no Config panel)
2. Right-click

### Targets

- Vegetation on grass, dirt, farmland, sand
- Grass, flowers, crops, saplings, etc.
- Large operations process ~48 positions per tick

### Height limits

Follows general height filtering.

### Common mistakes

- No effect on non-plants or non-fertilizable blocks
- Tree growth may extend beyond brush bounds (undo records actual changes)

### Recommended settings

| Scenario | Brush |
|----------|-------|
| Fertilize crops | Box over farmland |
| Quick greening | Medium sphere |

---

## Batch Plant

**What it does**: Spawns plants in the brush by density and cluster settings.

### How to use

1. Select **Batch Plant**, click **Config**
2. Choose plant type and parameters
3. Right-click

### Plant types

| Type | Description |
|------|-------------|
| **Trees** | Species or **Biome Adaptive**; uses Minecraft tree generator |
| **Flowers** | Flower group or **Biome Adaptive** |
| **Grass** | Grass, ferns, low vegetation |
| **Custom** | Free selection; defaults used if list empty |

### Other parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| Plant density | 10–100% | Spawn probability per area |
| Cluster Size | 0–100% | Spatial clustering (different algorithms for trees vs flowers) |
| Respect Biomes | On/Off | Default on; toggleable directly in the config sidebar |

### Height limits

Follows general height filtering; plants need valid ground.

### Common mistakes

- Low density may spawn almost nothing
- Trees need vertical clearance

### Recommended settings

| Scenario | Type | Density | Cluster |
|----------|------|---------|---------|
| Sparse forest | Trees, Biome Adaptive | 30–40% | Default |
| Flower field | Flowers, Plains | 50–70% | Medium |
| Meadow | Grass | 40–60% | Default |

---

## Shoreline Process

**What it does**: Detects water edges in the brush and blends surface materials inland by horizontal distance; optional vegetation. **Does not change terrain height.**

### How to use

1. Select **Shoreline Process**, click **Config**
2. Choose shoreline type and width
3. Right-click water's edge

### Shoreline types

| Type | Description |
|------|-------------|
| **Beach** | Sand transition for oceans and lakes |
| **Embankment** | Dirt/grass transition |
| **Adaptive** | Biome-based (e.g. red sand in desert, snow in snowy biomes) |
| **Muddy** | Swamp style |
| **Rocky** | Rocky shore |
| **Custom** | Custom blocks and plants |

### Other parameters

| Parameter | Range | Description |
|-----------|-------|-------------|
| Shoreline width | 1–10 blocks | Horizontal transition from water |
| Vegetation | On/Off | Disabled for Custom type |
| Vegetation density | 0–100% | Plant density on shore |
| Above/Below height | Mutually exclusive | Requires non–No Limit height mode |

### Common mistakes

- Brush must cover the **water–land boundary**—clicking deep water alone may have no effect
- Does not reshape shore slope—only replaces surface blocks

### Recommended settings

| Scenario | Type | Width |
|----------|------|-------|
| Lake beach | Beach | 3–4 |
| Natural riverbank | Adaptive | 3–5 |
| Swamp | Muddy | 4–6 |

> Material and biome rules: [Shoreline Presets](shoreline.md).

---

## Fluid Fill/Drain

**What it does**: Fills air and replaceable blocks inside the brush up to a target surface height with Water or Lava, or drains matching fluids cleanly.

### How to use

1. Select **Fluid Fill/Drain** in the left config sidebar
2. Choose **Fill** or **Drain**
3. Choose **Water** or **Lava**
4. For an exact water level when filling, set **Lock Current Y** or **Custom Height** under **Height Config**
5. Right-click the target area

### Behavior & surface Y

| Operation | Behavior |
|-----------|----------|
| **Fill** | Fills air and replaceable blocks at `Y ≤ surfaceY` inside the brush; Water also sets `waterlogged=true` on waterloggable blocks |
| **Drain** | Removes all matching fluid inside the brush; Water also removes bubble columns, clears `waterlogged` states, and clears inherently submerged aquatic plants without `WATERLOGGED` (e.g. seagrass, kelp) |

- **Fill surface Y**: follows **Height Config** (`lockedHeight` for Lock/Custom, `foot Y − 1` for Follow Player, raw aimed block Y when No Limit — unaffected by brush anchor offset).
- **Drain** ignores surface Y cutoff and clears all matching fluid inside the brush. Both Fill and Drain support `Ctrl+Z` undo cleanly even if flowing fluid backfilled.

### Recommended settings

| Scenario | Operation / Fluid | Height |
|----------|-------------------|--------|
| Fill a lake to exact level | Fill + Water | Custom Y=62 (or Lock) |
| Nether lava basin | Fill + Lava | Lock Current Y |
| Dry an underwater build site | Drain + Water | No Limit |

---

## Two-Point Ramp

**What it does**: Sets start point A and end point B, then builds a smooth graded ramp or path between them with cosine-blended side slopes and carved headroom clearance.

### How to use

1. Select **Two-Point Ramp** in the left config sidebar and tune width, edge blend, clearance, and surface material (or **middle-click** any block in-world to sample the road surface)
2. **First right-click** sets start point A: a green anchor box and a **3D guide line** from A to your crosshair appear (turning red if > 128 blocks), and the bottom-left HUD displays live horizontal distance, `ΔY`, and grade `%`
3. **Second right-click** sets end point B and builds the ramp
4. **Sneak + right-click** anytime to clear the stored start point

### Parameters

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| **Ramp Width** | 1–25 blocks | 5 | Flat core width of the path |
| **Edge Blend** | 0–8 blocks | 2 | Cosine-blended side transition into surrounding terrain |
| **Clearance** | 0–12 blocks | 4 | Headroom carved clear above the ramp core (skips fluids) |
| **Surface** | Adaptive Biome / Specific Block | Adaptive | Specific Block defaults to Cobblestone; fills downward up to 24 blocks to solid ground |

### Common mistakes

- Maximum horizontal distance between A and B is **128 blocks**; chain multiple segments for longer roads
- Start/end points use the raw aimed block and are **not** affected by brush geometry or anchor; 3D brush geometry preview is automatically hidden in Two-Point Ramp mode so only the anchor box, 3D guide line, and target highlight are shown
- The flat ramp core stays strictly within the A→B segment bounds; changing dimensions automatically clears any stored anchor from the previous dimension

### Recommended settings

| Scenario | Width | Edge Blend | Clearance | Surface |
|----------|-------|------------|-----------|---------|
| Natural mountain trail | 3–5 | 2–3 | 4 | Adaptive Biome |
| Castle road | 7–11 | 3–4 | 6 | Specific Block (e.g. Cobblestone) |
| Tunnel ramp | 5–7 | 0–1 | 5–6 | Specific Block |

> Step-by-step guides: [Workflows](workflows.md).
