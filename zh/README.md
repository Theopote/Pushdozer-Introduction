# Pushdozer 简介

> Pushdozer 是一个操作简单、功能强大的 Minecraft 地形编辑模组，为建筑师和创作者提供直观的大规模地形修改工具。无论是平整山地、挖掘隧道、批量种植植被，还是处理水岸与表层转换，Pushdozer 都能让这些工作变得轻而易举。

**当前文档版本：v1.2.0** · Minecraft 1.21.10 · Fabric · 支持 11 种语言

## 核心特性

- 🚀 **高效地形编辑** — 服务端权威执行，支持批处理与多人同步
- 🎨 **11 种工作模式** — 挖掘、铺设、**整平到标高**、平滑（4 变体）、表面粗糙、表层转换（含坡度过滤）、撒骨粉、批量种植、水岸处理、**注水/抽水**、**两点坡道**（飞出面板按 4 大工作流分组）
- 📐 **8 种笔刷几何体 + 3 种锚点 + 4 种边缘衰减** — 球体、长方体、正八面体、圆柱体、圆锥体、椭球体、正四面体、三棱柱；支持中心/贴地/顶齐对齐，整平/平滑/表面粗糙支持硬边/线性/余弦/高斯边缘衰减
- 📏 **4 套标高系统 + 3D 网格** — 标高不限、实时跟随玩家、锁定当前高度、自定义标高，支持 3D 水平参考网格
- ⚡ **4 种预览模式 + 状态栏 HUD** — 线框、点云、表面、不显示；手持工具时左下角常驻状态栏 HUD（含撤销深度与物品栏自动避让），支持 `Ctrl/Alt+滚轮` 快捷调参
- 🔍 **方块过滤** — 精确选择允许破坏的方块类型
- 🔄 **撤销/重做与连刷合并** — 每名玩家每维度 30 步历史；按住右键拖动连续操作自动合并为单次撤销
- 🌐 **多人联机与服主控制** — 地形操作实时同步、每人独立配置；内置 `pushdozer_server.json` 权限/白名单/冷却/禁用模式控制与 `/pushdozer reload` 热重载

[开始使用 →](basic.md) · [速查表 →](cheatsheet.md) · [操作教程 →](workflows.md) · [参数调优 →](tuning.md) · [界面指南 →](visual-guide.md) · [参考手册 →](reference.md)

## 下载与反馈

| 来源 | 说明 |
|------|------|
| [Modrinth](https://modrinth.com/mod/pushdozer) | **官方推荐**稳定发布版下载 |
| [GitHub Releases](https://github.com/Theopote/Pushdozer_Mod/releases) | 模组源码仓库发布页 |
| [提交 Issue](https://github.com/Theopote/Pushdozer_Mod/issues) | 反馈 Bug 与功能建议 |
| [Discord 社区](https://discord.gg/jjr8WmPZ) | 交流与讨论 |

> 请从 Modrinth 或 GitHub Releases 下载最新安装包。
