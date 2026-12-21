# 文档人工验收清单

自动检查（`verify-docs.mjs`）无法覆盖全部 UI 控件名称、条件显示与保存行为。每次模组 UI 变更后，请逐项对照 `ui/sidebar/` 与 `client/` Java 源文件验收中英文 `config-ui.md` 与 `modes.md`。

## 左侧配置侧边栏分区（`ui/sidebar/`）

| 分区 | Java 类 | 关键控件 | 文档位置 |
|------|---------|----------|----------|
| 工作模式 | `WorkModeSection` | 2 列飞出选择器（10 种模式）+ 各模式内联参数 | config-ui.md |
| 笔刷形状 | `BrushShapeSection` | 2 列飞出选择器（8 种几何体）+ 内联尺寸滑块（1–64）+ 笔刷锚点三选一（中心/贴地/顶齐） | config-ui.md, shapes.md |
| 标高配置 | `HeightSection` | 2 列飞出选择器（4 种模式）+ 自定义 Y 滑块（−64..320）/ 重新锁定 + 标高 3D 网格开关 | config-ui.md, height.md |
| 显示模式 | `DisplayModeSection` | 2×2 单选网格（不显示/线框/点云/表面） | config-ui.md, view.md |
| 最大操作距离 | `GeneralSection` | 距离滑块（1–99）+ 状态栏 HUD 开关 | config-ui.md, view.md |

### 几何体尺寸滑块（`BrushShapeSection.addGeometrySliders`）

| 几何体 | UI 滑动条 | 文档位置 |
|--------|-----------|----------|
| 球体 | 半径 | config-ui.md |
| 长方体 | 长度、宽度、高度 | config-ui.md |
| 正八面体 | 半径 | config-ui.md |
| 圆柱体 | 半径、高度 | config-ui.md |
| 圆锥体 | 半径、高度 | config-ui.md |
| 椭球体 | X 半径、Z 半径、Y 半径 | config-ui.md |
| 正四面体 | **仅边长** | config-ui.md |
| 三棱柱 | 边长、高度 | config-ui.md |

## 10 种工作模式内联控件（`WorkModeSection.java`）

| # | 模式 | 方法 | 对照结果 | 备注 |
|---|------|------|----------|------|
| 1 | 挖掘模式 | `layoutExcavate` | ✅ | 方块多选按钮（显示已选数）；空态警示 + 一键选入常用地形 |
| 2 | 铺设模式 | `layoutPlace` | ✅ | 自适应生物群系 / 指定方块并排单选；指定方块时显示图标+选块按钮 |
| 3 | 平滑模式 | `layoutSmooth` | ✅ | 4 变体 2×2 单选；强度 10%–100%；提升/降低时显示「抬升强度/降低强度」+「边缘混合」0%–100%；重置按钮 |
| 4 | 表面粗糙 | `layoutSurfaceRoughen` | ✅ | 粗糙 10%–200%、基底平滑 0%–100%、自动噪声参数、噪声种子重掷；关闭自动后展开频率（带波长）/ 持久性 10%–90%（0.1–0.9）/ 八度 1–6；重置按钮 |
| 5 | 表层转换 | `layoutSurfaceConvert` | ✅ | 最多 5 种方块、分布模式、坡度过滤（+ 10°–80° 阈值）、地下转换深度（0–16 格）、允许转换人工方块、添加/均匀分配、重置按钮 |
| 6 | 撒骨粉 | `layoutBoneMeal` | ✅ | 仅提示文字 |
| 7 | 批量种植 | `layoutBatchPlant` | ✅ | 树木/花朵/草类/自定义；密度钳制 ≥10%；成片大小 0–100%；遵守生物群系规则开关；重置按钮 |
| 8 | 水岸材质过渡 | `layoutShoreline` | ✅ | 6 类型、宽度 1–10、自定义并排选方块/植物、植被密度、互斥标高上下复选框、重置按钮 |
| 9 | 注水/抽水 | `layoutFluidFill` | ✅ | 注水/抽水单选 + 水/岩浆单选 + 液面高度提示 |
| 10 | 两点坡道 | `layoutRampPath` | ✅ | 宽度 1–25、边缘过渡 0–8、净空 0–12、自适应/指定方块（默认圆石）、操作提示、重置按钮 |

## 客户端效率与服务端管理

- 快捷键：`KeyBindings.java`（主手或副手持有推土机均生效）
- 滚轮调参：`QuickScrollAdjuster.java`（`Ctrl+滚轮` ±1/`+Shift` ±3；`Alt+滚轮` ±1/`+Shift` ±5）
- 取样滴管：`ClientEyedropper.java` + `ItemPickMixin.java`（中键吸取材质；`Shift+中键` 吸取自定义标高）
- 连刷合并：`StrokeSessionController.java` + `UndoRedoManager.java`
- 状态 HUD：`PushdozerHudOverlay.java`（含坡道实时 `L / ΔY / 纵坡%` 读数）与 `TargetBlockHighlightRenderer.java`（含坡道 A→B 3D 引导线）
- 服务端配置与命令：`PushdozerServerConfig.java`（`config/pushdozer_server.json`）与 `/pushdozer reload`

## GitHub Pages 发布

当前工作流使用 `peaceiris/actions-gh-pages@v4` 推送到 **`gh-pages` 分支**。

一次性设置：**Settings → Pages → Deploy from a branch → `gh-pages` → / (root)**，然后 Re-run **Deploy documentation to GitHub Pages**。

## 截图

见 [visual-guide.md · 截图清单](zh/visual-guide.md#截图清单)。
