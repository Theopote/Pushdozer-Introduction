# Height System

The height system controls vertical restrictions during Pushdozer operations. Configure it in the **Height Config** panel.

---

## Height cross-section (side view)

```
Reference ─────────── Y=64 ───────────
              Excavate ↑ allowed above
              Place    ↓ allowed below

No Limit:     no Y restriction for excavate/place
Follow Player: reference Y = foot level, updates as you move
Lock/Custom:  reference Y = lockedHeight, fixed
```

---

## Four Height Modes

### No Limit (NO_LIMIT)

- No vertical restriction
- All work modes unrestricted by Y
- Best for complex 3D editing, tunnels, shafts

### Follow Player (FOLLOW_PLAYER)

- Reference Y = player's current foot block level
- Updates in real time as you move
- Best for editing while walking

### Lock Player Height (LOCKED_ONCE)

- Captures foot Y when activated → `lockedHeight`
- No longer follows movement
- Best for fixed horizontal surfaces

### Custom Height (CUSTOM)

- Set Y via slider (−64 to 320), or hold Pushdozer and press **`Shift` + Middle-click** on any block to sample its Y coordinate directly
- Stored in `lockedHeight`
- Best for specific building floors

### Live Per-Mode Semantics

The bottom of the **Height Config** sidebar section dynamically displays what the active height means for the current work mode (e.g., `excavate Y ≥ 65`, `place Y ≤ 64`, `flatten to Y = 64`, `fluid surface Y = 64`, or `height limit not used`).

### 3D Elevation Reference Grid

Whenever Height Mode is not **No Limit** and brush preview is active, an **amber 3D horizontal reference grid** (2-block spacing) is drawn at the active elevation plane. Toggle it in the **Height Config** section of the config sidebar (**Elevation Grid**, `preview.showElevationPlane`).

---

## Height Rules by Mode

### Excavate

| Height Mode | Breakable Y Range |
|-------------|-------------------|
| No Limit | Any |
| Follow Player | Y ≥ player foot Y |
| Lock / Custom | Y ≥ lockedHeight + 1 |

### Place

| Height Mode | Placeable Y Range |
|-------------|-------------------|
| No Limit | Any |
| Follow Player | Y ≤ player foot Y − 1 |
| Lock / Custom | Y ≤ lockedHeight |

### Flatten to Height

| Height Mode | Target Elevation Y |
|-------------|--------------------|
| No Limit | Aimed block Y |
| Follow Player | Player foot `Y − 1` |
| Lock / Custom | `lockedHeight` |

Cuts terrain above the target Y and fills terrain below it in a single pass; edge blending is controlled by **Edge Falloff**.

### Smooth / Surface Roughen / Surface Convert / Bone Meal / Batch Plant / Two-Point Ramp

| Height Mode | Behavior |
|-------------|----------|
| All | **Not restricted by height** (height applies to Excavate, Place, Flatten, Shoreline, and Fluid Fill surface) |

### Fluid Fill/Drain

| Height Mode | Fill Surface Y (`surfaceY`) | Drain Behavior |
|-------------|-----------------------------|----------------|
| No Limit | Aimed block Y (`basePos.getY()`) | Drains all matching fluid in brush |
| Follow Player | Player foot `Y − 1` | Same |
| Lock / Custom | `lockedHeight` | Same |

Fill only fills air, replaceable blocks, and waterloggable blocks at `Y ≤ surfaceY` inside the brush.

### Shoreline Process

| Height Mode | Extra Toggles |
|-------------|---------------|
| No Limit | Above/Below toggles **disabled** |
| Follow / Lock / Custom | **Operate Above** or **Below** (mutually exclusive) |

> Out-of-range blocks are **silently skipped** with no chat message.

---

## Shoreline Height Restrictions

| Toggle | Behavior |
|--------|----------|
| **Operate Above Height** | Shoreline only above reference height |
| **Operate Below Height** | Shoreline only below reference height |

- **Mutually exclusive**
- Requires a non–No Limit height mode first
- Tooltip explains when toggles are disabled

---

## Typical Usage

| Scenario | Recommended | With Mode |
|----------|-------------|-----------|
| Flat ground | Lock Player Height | **Flatten to Height** (cut & fill in one pass), or Excavate / Place separately |
| Clear above foot only | Follow Player | Excavate |
| Underground digging | No Limit | Excavate |
| Build at Y=64 | Custom Y=64 | Excavate or Place |
| Shoreline near water only | Follow + Below | Shoreline |
| Flood a lake to exact Y=62 | Custom Y=62 or Lock | Fluid Fill/Drain |

---

## Examples

### Precise Horizontal Cut

1. Stand on target level
2. Height → **Lock Player Height**
3. Excavate + Box (height 1–3)
4. Right-click → clears only above locked height

### Fill to Foot Level

1. Height → **Lock Player Height**
2. Place mode
3. Right-click → fills at and below locked height

---

## Related Docs

- [Config Screen — Height Config section](config-ui.md#3-height-config-section)
- [Reference — Height messages](reference.md#height-mode)
- [Shoreline Presets — Height restrictions](shoreline.md#height-restrictions)
