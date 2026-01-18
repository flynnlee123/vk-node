<p align="center">
  <a href="https://vibekanban.com">
    <picture>
      <source srcset="frontend/public/vibe-kanban-logo-dark.svg" media="(prefers-color-scheme: dark)">
      <source srcset="frontend/public/vibe-kanban-logo.svg" media="(prefers-color-scheme: light)">
      <img src="frontend/public/vibe-kanban-logo.svg" alt="Vibe Kanban Logo">
    </picture>
  </a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>中文</strong>
</p>

<p align="center">让 Claude Code、Gemini CLI、Codex、Amp 等编码智能体的效率提升 10 倍……</p>
<p align="center">
  <a href="https://www.npmjs.com/package/vibe-kanban"><img alt="npm" src="https://img.shields.io/npm/v/vibe-kanban?style=flat-square" /></a>
  <a href="https://github.com/BloopAI/vibe-kanban/blob/main/.github/workflows/publish.yml"><img alt="Build status" src="https://img.shields.io/github/actions/workflow/status/BloopAI/vibe-kanban/.github%2Fworkflows%2Fpublish.yml" /></a>
  <a href="https://deepwiki.com/BloopAI/vibe-kanban"><img src="https://deepwiki.com/badge.svg" alt="Ask DeepWiki"></a>
</p>

<h1 align="center">
  <a href="https://jobs.polymer.co/vibe-kanban?source=github"><strong>我们正在招聘！</strong></a>
</h1>

![](frontend/public/vibe-kanban-screenshot-overview.png)

## 概览

AI 编码智能体正在越来越多地编写世界上的代码，而人类工程师也将更多时间投入到规划、评审与任务编排中。Vibe Kanban 让这一流程更顺畅，帮助你：

- 轻松切换不同的编码智能体
- 并行或串行编排多个智能体的执行
- 快速评审产出并一键启动开发服务器
- 跟踪智能体正在处理的任务状态
- 集中管理编码智能体的 MCP 配置
- 在远程服务器运行 Vibe Kanban 时，通过 SSH 远程打开项目

你可以在这里观看视频概览：https://youtu.be/TFT3KnZOOAk

## 安装

请先确保你已经登录/认证了你常用的编码智能体。完整的受支持列表见文档：https://vibekanban.com/docs

然后在终端运行：

```bash
npx vibe-kanban
```

## 文档

最新文档与使用指南请访问：https://vibekanban.com/docs

## 支持

功能需求请使用 [GitHub Discussions](https://github.com/BloopAI/vibe-kanban/discussions) 发起讨论。Bug 请在本仓库提交 issue。

## 贡献

我们更倾向于先通过 [GitHub Discussions](https://github.com/BloopAI/vibe-kanban/discussions) 或 [Discord](https://discord.gg/AC4nwVtJM3) 与核心团队讨论想法与改动，以便对齐实现细节与路线图。请不要在未沟通的情况下直接提交 PR。

## 开发

### 前置依赖

- [Rust](https://rustup.rs/)（最新稳定版）
- [Node.js](https://nodejs.org/)（>=18）
- [pnpm](https://pnpm.io/)（>=8）

额外开发工具：
```bash
cargo install cargo-watch
cargo install sqlx-cli
```

安装依赖：
```bash
pnpm i
```

### 运行开发服务器

```bash
pnpm run dev
```

这会启动后端。一个空的数据库会从 `dev_assets_seed` 目录复制出来。

### 构建前端

仅构建前端：

```bash
cd frontend
pnpm build
```

### 从源码构建（macOS）

1. 运行 `./local-build.sh`
2. 通过 `cd npx-cli && node bin/cli.js` 测试

### 环境变量

以下环境变量可在构建时或运行时配置：

| 变量 | 类型 | 默认值 | 说明 |
|----------|------|---------|-------------|
| `POSTHOG_API_KEY` | 构建时 | 空 | PostHog 分析 API Key（为空则禁用分析） |
| `POSTHOG_API_ENDPOINT` | 构建时 | 空 | PostHog 分析端点（为空则禁用分析） |
| `PORT` | 运行时 | 自动分配 | **生产环境**：服务端口。**开发环境**：前端端口（后端使用 `PORT+1`） |
| `BACKEND_PORT` | 运行时 | `0`（自动分配） | 后端服务端口（仅开发模式，用于覆盖 `PORT+1`） |
| `FRONTEND_PORT` | 运行时 | `3000` | 前端开发服务器端口（仅开发模式，用于覆盖 `PORT`） |
| `HOST` | 运行时 | `127.0.0.1` | 后端服务监听地址 |
| `MCP_HOST` | 运行时 | `HOST` 的值 | MCP 服务连接地址（Windows 下当 `HOST=0.0.0.0` 时请使用 `127.0.0.1`） |
| `MCP_PORT` | 运行时 | `BACKEND_PORT` 的值 | MCP 服务连接端口 |
| `DISABLE_WORKTREE_ORPHAN_CLEANUP` | 运行时 | 未设置 | 禁用 git worktree 清理（用于调试） |

**构建时变量**需在运行 `pnpm run build` 时提供。**运行时变量**会在应用启动时读取。

### 远程部署

当你在远程服务器上运行 Vibe Kanban（例如通过 systemctl、Docker 或云托管）时，可以配置编辑器通过 SSH 打开项目：

1. **通过隧道访问**：使用 Cloudflare Tunnel、ngrok 等方式暴露 Web UI
2. 在 Settings → Editor Integration 中配置 **Remote SSH**：
   - 将 **Remote SSH Host** 设置为服务器域名或 IP
   - 将 **Remote SSH User** 设置为 SSH 用户名（可选）
3. **前置条件**：
   - 本地机器能通过 SSH 访问远程服务器
   - 已配置 SSH Key（免密）
   - 安装 VSCode Remote-SSH 插件

配置完成后，“Open in VSCode” 按钮会生成类似 `vscode://vscode-remote/ssh-remote+user@host/path` 的 URL，用于打开本地编辑器并连接远程服务器。

详见文档：https://vibekanban.com/docs/configuration-customisation/global-settings#remote-ssh-configuration
