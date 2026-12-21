# Display Modes

Pushdozer provides 4 brush preview modes. Default is **Wireframe**. Press `V` to cycle:

**Wireframe → Point Cloud → Surface → None → Wireframe → …**

You can also pick any mode in one click from the **Display Mode** 2×2 grid in the left config sidebar.

Previews and 3D guides are client-side only and do not affect the actual operation area.

## Wireframe

- Shows the brush boundary as a wireframe outline
- Low performance cost, suitable for most scenarios
- Helps with precise alignment and range judgment
- **Recommended as the default mode**

## Point Cloud

- Shows surface blocks within the brush area as a point cloud
- More intuitive preview of the affected area than wireframe
- Slightly higher performance cost
- Best for previewing place, smooth, and other surface operations

## Surface

- Shows the brush volume as semi-transparent white exterior faces
- More intuitive volume preview than point cloud
- Higher performance cost than wireframe; use wireframe or none for very large brushes
- Best when you need to see the solid extent of the brush

## None

- No preview displayed
- Best performance
- For experienced users doing rapid operations
- Reduces visual clutter when recording videos

## Operation Distance & Quick Scroll

Max operation distance controls how far you can reach (default 20, range 1–99).

- Press `↑` / `↓` to adjust by ±1 (also works inside the config sidebar)
- Hold `Alt + Scroll` to adjust by ±1 (hold `Shift` for ±5)
- Or drag the slider in the bottom section of the config sidebar

> **Tip**: Distance affects reach, not brush size. Adjust based on your needs to avoid accidentally modifying distant terrain.

---

## Additional Client Visual Aids

### Bottom-Left Status HUD

While holding Pushdozer with no screen open, a compact 3-line dark card appears in the bottom-left corner (toggleable via **Status HUD** in the config sidebar). When the window is narrow or the card would overlap the vanilla bottom hotbar, the HUD **automatically shifts above the hotbar**:

| Line | Contents |
|------|----------|
| Line 1 | Active work mode (with smooth variant, fluid op + type, or ramp `W=width` plus live `L=dist ΔY=rise grade%` once start A is set, turning red over 128 blocks); turns green with a `●` dot during a continuous right-click drag stroke |
| Line 2 | Live undo depth (e.g. `Undo:4/30`), synced from the server for the current dimension |
| Line 3 | Active height limit (`Y=64` / `Y=64 ↕` / `Free`) and max operation distance |

### Target Block Highlight

While holding Pushdozer, a **cyan 3D wireframe outline** highlights the block targeted by your crosshair—even beyond vanilla reach (opaque when hitting a block, semi-transparent when aiming at max distance in mid-air). In **Two-Point Ramp** mode, the 3D brush geometry preview is automatically hidden to avoid clutter; once start point A is set, a green anchor box and a **3D guide line** from A to your crosshair are rendered (gold within 128 blocks, red when out of range).

### 3D Elevation Grid

Whenever Height Mode is not **No Limit** and brush preview is active, an **amber 3D horizontal reference grid** (2-block spacing) renders at the active elevation plane. Toggle it anytime in the **Height Config** section of the config sidebar.
