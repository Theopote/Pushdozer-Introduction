# Pushdozer

Pushdozer 模组使用文档（适用于 v1.2.0+）。涵盖安装入门、侧边栏配置界面、11 种工作模式、笔刷与标高、状态栏 HUD 与快捷滚轮、实战教程、多人服务器配置、参数参考与常见问题等主题。

在线文档：[https://theopote.github.io/Pushdozer-Introduction](https://theopote.github.io/Pushdozer-Introduction)

## 链接

- 模组源码：[github.com/Theopote/Pushdozer_Mod](https://github.com/Theopote/Pushdozer_Mod)
- 下载（推荐）：[Modrinth](https://modrinth.com/mod/pushdozer)
- 下载（备选）：[GitHub Releases](https://github.com/Theopote/Pushdozer_Mod/releases)
- Discord：[discord.gg/jjr8WmPZ](https://discord.gg/jjr8WmPZ)

## 下载说明

| 来源 | 说明 |
|------|------|
| **Modrinth** | 官方推荐下载入口，提供稳定发布版 |
| **GitHub Releases**（Pushdozer_Mod） | 模组源码仓库的发布页 |

文档版本与模组 `gradle.properties` / `fabric.mod.json` 中的版本号对齐（当前 **v1.2.0**，Minecraft 1.21.10，Fabric Loader ≥ 0.19.5）。

## 文档许可

- 本仓库 Markdown 文档文字：[CC BY 4.0](LICENSE)
- 模组源码：[MIT License](https://github.com/Theopote/Pushdozer_Mod/blob/main/LICENSE)
- `docs/assets/` 下 SVG 占位图：© Theopote，转载需署名
- 游戏截图（如有）：Minecraft 游戏画面，受 Mojang 使用条款约束

## 本地预览

文档使用 [Docsify](https://docsify.js.org/) 构建。在 `docs` 目录下启动本地服务器即可预览：

```bash
cd docs
npx serve .
# 或
python -m http.server 3000
```

然后访问 `http://localhost:3000`（默认中文首页）。

## 文档一致性检查

在仓库根目录运行（可选设置 `MOD_SOURCE` 指向 Pushdozer_Mod 源码）：

```bash
node scripts/verify-docs.mjs
npm ci
npx playwright install chromium
npm run test:docs
```

浏览器导航测试需要 Node.js 20 或更高版本及网络访问 Docsify 的 CDN。CI 会在 push/PR 时自动运行 `.github/workflows/docs-check.yml`；部署前也会执行这些检查。

GitHub Pages 部署说明见 [docs/DEPLOY.md](docs/DEPLOY.md)（需在 Settings → Pages 中选择 **Deploy from a branch → gh-pages**）。
