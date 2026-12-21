# 配置说明

> **建议**：优先使用游戏内配置界面（`K` 键）修改设置。直接编辑 JSON 文件可能导致格式错误。

## 配置文件

| 项目 | 值 |
|------|-----|
| 路径 | `.minecraft/config/pushdozer_config.json`（客户端/玩家）；`config/pushdozer_server.json`（服务端管理员） |
| 格式 | JSON，嵌套结构（`brush` / `surface` / `planting` / `shoreline` / `preview` / `fluid` / `ramp`） |

## 配置结构

客户端配置文件分为 **7 个**主要部分。以下为 **结构示意**（含 `{ ... }` 占位符），**不可直接复制粘贴**：

```json
{
  "workMode": "EXCAVATE",
  "brush": { "...": "见下方完整示例" },
  "surface": { "...": "见下方完整示例" },
  "planting": { "...": "见下方完整示例" },
  "shoreline": { "...": "见下方完整示例" },
  "preview": { "...": "见下方完整示例" },
  "fluid": { "...": "见下方完整示例" },
  "ramp": { "...": "见下方完整示例" }
}
```

### 完整默认配置（可直接复制）

以下为模组首次运行时的默认配置结构，所有字段均合法，可直接保存为 `pushdozer_config.json`：

```json
{
  "workMode": "EXCAVATE",
  "brush": {
    "breakableBlockIds": [],
    "ignoredBlockIds": [],
    "shape": "Box",
    "geometryType": "BOX",
    "brushAnchor": "CENTER",
    "brushFalloff": "COSINE",
    "radius": 5,
    "length": 5,
    "width": 5,
    "height": 5,
    "sphereRadius": 5,
    "cylinderRadius": 5,
    "coneRadius": 5,
    "octahedronRadius": 5,
    "tetrahedronEdgeLength": 5,
    "triangularPrismSideLength": 5,
    "boxHeight": 5,
    "cylinderHeight": 5,
    "coneHeight": 5,
    "sphereHeight": 5,
    "octahedronHeight": 5,
    "triangularPrismHeight": 5,
    "ellipsoidHeight": 5,
    "lockedHeight": 0,
    "heightMode": "NO_LIMIT",
    "isLockedOnceMode": false
  },
  "surface": {
    "placeMode": "ADAPTIVE_BIOME",
    "selectedNaturalBlockId": "minecraft:stone",
    "smoothStrength": 0.5,
    "directionalSmoothBlend": 0.65,
    "smoothVariant": "ADAPTIVE",
    "roughnessStrength": 0.5,
    "smoothingIntensity": 0.5,
    "noiseAutoScale": true,
    "noiseFrequency": 0.02,
    "noisePersistence": 0.5,
    "noiseOctaves": 4,
    "surfaceConvertBlocks": [
      { "blockId": "minecraft:grass_block", "percentage": 100.0 }
    ],
    "convertArtificialSurfaces": false,
    "surfaceConvertDistribution": "PATCHY",
    "surfaceConvertMaxBelowSurfaceDepth": 3,
    "surfaceConvertSlopeFilter": "ALL",
    "surfaceConvertSlopeAngle": 35
  },
  "planting": {
    "plantType": "TREES",
    "customPlantBlockIds": [],
    "plantDensity": 0.3,
    "selectedTree": "BIOME_ADAPTIVE",
    "selectedFlowerGroup": "BIOME_ADAPTIVE",
    "respectBiomes": true,
    "clusterScale": 0.05
  },
  "shoreline": {
    "shorelineType": "ADAPTIVE",
    "shorelineWidth": 3,
    "plantVegetationEnabled": true,
    "vegetationDensity": 0.1,
    "customShorelineBlocks": [],
    "customShorelinePlants": [],
    "shorelineHeightAboveEnabled": false,
    "shorelineHeightBelowEnabled": false
  },
  "preview": {
    "displayMode": "WIREFRAME",
    "maxOperationDistance": 20,
    "hudEnabled": true,
    "showElevationPlane": true
  },
  "fluid": {
    "operation": "FILL",
    "fluidType": "WATER"
  },
  "ramp": {
    "width": 5,
    "softEdge": 2,
    "clearanceHeight": 4,
    "surfaceMode": "ADAPTIVE_BIOME",
    "surfaceBlockId": "minecraft:cobblestone"
  }
}
```

> `noiseSeed` 由模组在运行时自动生成，无需手动填写。

### workMode — 工作模式

| 值 | 说明 |
|----|------|
| `EXCAVATE` | 挖掘模式 |
| `PLACE` | 铺设模式 |
| `SMOOTH` | 平滑模式 |
| `SURFACE_ROUGHEN` | 表面粗糙 |
| `SURFACE_CONVERT` | 表层转换 |
| `BONE_MEAL` | 撒骨粉 |
| `BATCH_PLANT` | 批量种植 |
| `SHORELINE_PROCESS` | 水岸材质过渡 |
| `FLUID_FILL` | 注水/抽水 |
| `RAMP_PATH` | 两点坡道 |
| `FLATTEN` | 整平到标高 |

### brush — 笔刷与标高

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `geometryType` | 几何体类型 | `BOX` |
| `brushAnchor` | 笔刷垂直锚点（`CENTER` / `BOTTOM` / `TOP`） | `CENTER` |
| `brushFalloff` | 边缘衰减曲线（`HARD` / `LINEAR` / `COSINE` / `GAUSSIAN`） | `COSINE` |
| `radius` / `length` / `width` / `height` 等 | 各几何体尺寸参数 | `5` |
| `heightMode` | 标高模式 | `NO_LIMIT` |
| `lockedHeight` | 锁定/自定义标高值 | `0` |
| `breakableBlockIds` | 允许破坏的方块 ID 列表 | `[]`（**空=不可破坏任何方块**，需手动选择） |
| `ignoredBlockIds` | 忽略不破坏的方块 ID 列表 | 水、岩浆、空气等 |

**geometryType 可选值**：`SPHERE`、`BOX`、`OCTAHEDRON`、`CYLINDER`、`CONE`、`ELLIPSOID`、`TETRAHEDRON`、`TRIANGULAR_PRISM`

**heightMode 可选值**：`NO_LIMIT`、`FOLLOW_PLAYER`、`LOCKED_ONCE`、`CUSTOM`

### surface — 表面处理

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `placeMode` | 铺设方式 | `ADAPTIVE_BIOME` |
| `selectedNaturalBlockId` | 指定的自然方块 ID | `minecraft:stone` |
| `smoothVariant` | 平滑变体 | `ADAPTIVE` |
| `smoothStrength` | 平滑强度 | `0.5` |
| `smoothingIntensity` | 重塑强度 | `0.5` |
| `roughnessStrength` | 粗糙强度 | `0.5` |
| `noiseAutoScale` | 噪声自动缩放 | `true` |
| `noiseFrequency` | 噪声频率 | `0.02` |
| `noisePersistence` | 噪声持久性 | `0.5` |
| `noiseOctaves` | 噪声八度数 | `4` |
| `surfaceConvertBlocks` | 表层转换方块列表及占比 | 草方块 100% |
| `surfaceConvertDistribution` | 分布模式 | `PATCHY`（自然斑块） |
| `convertArtificialSurfaces` | 允许转换人工方块 | `false` |
| `surfaceConvertMaxBelowSurfaceDepth` | 地下转换深度（0–16 格，侧边栏可调） | `3` |
| `surfaceConvertSlopeFilter` | 坡度过滤（`ALL` / `FLAT_ONLY` / `STEEP_ONLY`） | `ALL` |
| `surfaceConvertSlopeAngle` | 坡度阈值（10–80°） | `35` |

**placeMode 可选值**：`ADAPTIVE_BIOME`、`NATURAL_BLOCK`

**smoothVariant 可选值**：`STANDARD`、`ADAPTIVE`、`RAISE`、`LOWER`

**surfaceConvertDistribution 可选值**：`PATCHY`（自然斑块）、`SCATTER`（随机散布）

### planting — 种植

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `plantType` | 种植类型 | `TREES` |
| `plantDensity` | 种植密度（0.1–1.0） | `0.3`（30%） |
| `clusterScale` | 团簇大小 | `0.05`（5%） |
| `selectedTree` | 树种 | `BIOME_ADAPTIVE` |
| `selectedFlowerGroup` | 花组 | `BIOME_ADAPTIVE` |
| `customPlantBlockIds` | 自定义植物 ID 列表 | `[]` |
| `respectBiomes` | 遵守生物群系规则 | `true` |

**plantType 可选值**：`TREES`、`FLOWERS`、`GRASS`、`CUSTOM`

**selectedTree 可选值**：`OAK`、`SPRUCE`、`BIRCH`、`JUNGLE`、`ACACIA`、`DARK_OAK`、`BIOME_ADAPTIVE`

**selectedFlowerGroup 可选值**：`PLAINS_FLOWERS`、`FOREST_FLOWERS`、`ALL_FLOWERS`、`BIOME_ADAPTIVE`

### shoreline — 水岸

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `shorelineType` | 水岸类型 | `ADAPTIVE` |
| `shorelineWidth` | 水岸宽度（1–10） | `3` |
| `plantVegetationEnabled` | 启用植被种植 | `true` |
| `vegetationDensity` | 植被密度（0–1） | `0.1`（10%） |
| `customShorelineBlocks` | 自定义方块 ID 列表 | `[]` |
| `customShorelinePlants` | 自定义植物 ID 集合 | `[]` |
| `shorelineHeightAboveEnabled` | 仅在标高以上操作 | `false` |
| `shorelineHeightBelowEnabled` | 仅在标高以下操作 | `false` |

**shorelineType 可选值**：`BEACH`、`EMBANKMENT`、`ADAPTIVE`、`MUDDY`、`ROCKY`、`CUSTOM`

### preview — 预览、距离与 HUD

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `displayMode` | 显示模式 | `WIREFRAME` |
| `maxOperationDistance` | 最大操作距离（1–99） | `20` |
| `hudEnabled` | 左下角状态栏 HUD 开关 | `true` |
| `showElevationPlane` | 标高 3D 参考网格开关 | `true` |

**displayMode 可选值**：`WIREFRAME`、`POINT_CLOUD`、`SURFACE`、`NONE`

### fluid — 注水/抽水

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `operation` | 操作类型（`FILL` / `DRAIN`） | `FILL` |
| `fluidType` | 流体类型（`WATER` / `LAVA`） | `WATER` |

### ramp — 两点坡道

| 字段 | 说明 | 默认值 |
|------|------|--------|
| `width` | 核心路面宽度（1–25） | `5` |
| `softEdge` | 两侧边缘过渡宽度（0–8） | `2` |
| `clearanceHeight` | 上方净空高度（0–12） | `4` |
| `surfaceMode` | 核心路面材质模式（`ADAPTIVE_BIOME` / `NATURAL_BLOCK`） | `ADAPTIVE_BIOME` |
| `surfaceBlockId` | 指定方块时的方块 ID | `minecraft:cobblestone` |

---

## 服务端管理员配置（`pushdozer_server.json`）

多人服务器首次启动会在 `config/pushdozer_server.json` 自动生成服务端配置文件，修改后可在游戏内或控制台执行 `/pushdozer reload`（需 OP ≥ 2）即时生效：

```json
{
  "maxBrushRadius": 64,
  "minPermissionLevel": 0,
  "requireCreativeMode": false,
  "operationCooldownMs": 0,
  "whitelistEnabled": false,
  "allowedPlayers": [],
  "disabledWorkModes": []
}
```

| 字段 | 范围 / 类型 | 默认值 | 说明 |
|------|-------------|--------|------|
| `maxBrushRadius` | 1–64 | `64` | 多人服务器允许的最大笔刷尺寸参数 |
| `minPermissionLevel` | 0–4 | `0` | 使用推土机所需的最低 OP 权限等级 |
| `requireCreativeMode` | boolean | `false` | 是否强制要求处于创造模式 |
| `operationCooldownMs` | 0–60000 (ms) | `0` | 单玩家两次操作间的冷却时间 |
| `whitelistEnabled` | boolean | `false` | 是否启用玩家白名单（OP ≥ 2 自动豁免） |
| `allowedPlayers` | string[] | `[]` | 允许使用的玩家名称或 UUID（不区分大小写） |
| `disabledWorkModes` | string[] | `[]` | 禁用的工作模式枚举名（如 `"FLUID_FILL"`, `"RAMP_PATH"`） |

---

## 数据包标签扩展

Pushdozer 在 `data/pushdozer/tags/` 下提供方块与生物群系标签，可供数据包或整合包自定义扩展：

- `pushdozer:decorative`：铺设模式允许覆盖的装饰方块
- `pushdozer:surface_convertible_source`：表层转换额外允许转换的源方块（默认空）
- `pushdozer:surface_convert_protected`：表层转换强制保护不转换的方块（默认空）

## 旧版配置迁移

如果你之前使用过旧版 Pushdozer 的**扁平 JSON 结构**（顶层直接放 `radius`、`geometryType` 等字段，没有 `brush` 等嵌套节），模组会在加载 `pushdozer_config.json` 时自动识别并迁移到当前的嵌套格式，**无需手动处理**。文件名始终是 `pushdozer_config.json`。旧字段对应关系：

| 旧字段 | 新位置 |
|--------|--------|
| `workMode` | 顶层 `workMode` |
| `displayMode` | `preview.displayMode` |
| `shape` / `radius` / `length` 等 | `brush.*` |
| `maxOperationDistance` | `preview.maxOperationDistance` |
| `breakableBlockIds` | `brush.breakableBlockIds` |

## 配置示例

### 平整建筑用地（挖掘）

```json
{
  "workMode": "EXCAVATE",
  "brush": {
    "geometryType": "BOX",
    "length": 20,
    "width": 20,
    "height": 4,
    "heightMode": "LOCKED_ONCE",
    "lockedHeight": 64,
    "breakableBlockIds": [
      "minecraft:dirt",
      "minecraft:grass_block",
      "minecraft:stone",
      "minecraft:gravel"
    ]
  },
  "preview": {
    "displayMode": "WIREFRAME",
    "maxOperationDistance": 25
  }
}
```

### 山体自适应平滑

```json
{
  "workMode": "SMOOTH",
  "brush": {
    "geometryType": "SPHERE",
    "sphereRadius": 12,
    "heightMode": "NO_LIMIT"
  },
  "surface": {
    "smoothVariant": "ADAPTIVE",
    "smoothStrength": 0.4
  }
}
```

### 混合地表（表层转换）

```json
{
  "workMode": "SURFACE_CONVERT",
  "brush": {
    "geometryType": "SPHERE",
    "sphereRadius": 8
  },
  "surface": {
    "surfaceConvertBlocks": [
      { "blockId": "minecraft:grass_block", "percentage": 60.0 },
      { "blockId": "minecraft:dirt", "percentage": 25.0 },
      { "blockId": "minecraft:coarse_dirt", "percentage": 15.0 }
    ],
    "surfaceConvertDistribution": "PATCHY",
    "convertArtificialSurfaces": false
  }
}
```

### 批量造林

```json
{
  "workMode": "BATCH_PLANT",
  "brush": {
    "geometryType": "SPHERE",
    "sphereRadius": 15
  },
  "planting": {
    "plantType": "TREES",
    "selectedTree": "BIOME_ADAPTIVE",
    "plantDensity": 0.35,
    "clusterScale": 0.08,
    "respectBiomes": true
  }
}
```

### 湖泊沙滩（水岸）

```json
{
  "workMode": "SHORELINE_PROCESS",
  "brush": {
    "geometryType": "BOX",
    "length": 16,
    "width": 3,
    "height": 2
  },
  "shoreline": {
    "shorelineType": "BEACH",
    "shorelineWidth": 4,
    "plantVegetationEnabled": true,
    "vegetationDensity": 0.15
  }
}
```
