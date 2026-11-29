<p align="center">
  <img src="packages/workbench/public/logo.svg" width="96" alt="无限画布标志">
</p>

<h1 align="center">无限画布 (infinite-canvas)</h1>

无限画布是一款开源 AI 创作工作台。你可以在同一张画布上组织参考素材、连接生成步骤，并迭代图片、视频和音频作品。

> **上游来源**：本仓库基于 [basketikun/infinite-canvas](https://github.com/basketikun/infinite-canvas) 的 [v1.0.0](https://github.com/basketikun/infinite-canvas/tree/v1.0.0) 版本，保留原作者的版权声明，遵循 [MIT 许可证](LICENSE)。

## 核心功能

- **画布编排**：用节点和连线组织素材，支持多项目、撤销重做和项目导入导出。
- **AI 创作**：接入自定义模型渠道，支持文生图、参考图编辑，以及文本、视频和音频生成。
- **画布助手**：结合画布节点的上下文对话并插入结果；CLI 本地版支持通过 MCP 让外部助手操作画布。
- **素材与扩展**：管理素材和提示词，通过插件市场安装插件，或开发自己的画布节点和工作台页面。

## 快速开始

从源码启动需要 Node.js 22 或更高版本，以及 [项目指定版本的 pnpm](package.json)。

```bash
git clone https://github.com/lengxiaoyu6/infinite-canvas.git
cd infinite-canvas
pnpm install --frozen-lockfile
pnpm dev --open
```

以上命令启动 **CLI 本地版**，将作品保存到本机工作区。打开工作台后，可在「设置」中添加自己的模型渠道和 API 密钥。

- **纯 Web 版**：运行 `pnpm dev:web`，作品和渠道配置保存在浏览器。
- **桌面版**：运行 `pnpm dev:desktop`，与 CLI 本地版共用工作区。

> [!WARNING]
> CLI 本地服务没有登录保护，仅供个人在本机使用，请勿对外开放。项目仍在开发，升级前请备份本地数据。

## Docker 部署（纯 Web 版）

安装 Docker 和 Docker Compose 后，使用上游发布镜像 `ghcr.io/basketikun/infinite-canvas:latest` 启动：

```bash
git clone https://github.com/lengxiaoyu6/infinite-canvas.git
cd infinite-canvas
docker compose up -d
```

如果要部署本仓库的当前源码，在仓库根目录运行以下命令，替代 `docker compose up -d`：

```bash
docker compose -f docker-compose.local.yml up -d --build
```

启动后访问 [http://localhost:3000](http://localhost:3000)；远程部署时将 `localhost` 换成服务器地址。Docker 只运行纯 Web 版，画布、素材和 API 密钥保存在访问者的浏览器，不支持外部 Agent 通过 MCP 连接。

## 文档

- [快速开始](apps/docs/content/docs/overview/quick-start.mdx) · [完整功能](apps/docs/content/docs/overview/features.mdx)
- [画布节点手册](apps/docs/content/docs/canvas/canvas-node-manual.mdx) · [画布快捷键](apps/docs/content/docs/canvas/canvas-shortcuts.mdx)
- [本地开发](apps/docs/content/docs/development/local-development.mdx) · [Docker 部署](apps/docs/content/docs/overview/docker.mdx) · [桌面版说明](apps/desktop/README.md)
- [CLI 与 MCP](apps/cli/README.md) · [插件开发](apps/docs/content/docs/development/plugin-development.mdx) · [安全说明](SECURITY.md)
