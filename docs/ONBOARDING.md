# Understand Anything — 新人 Onboarding 指南

> 基于 `.understand-anything/knowledge-graph.json` 生成  
> 分析时间：2026-05-26 · commit `1a16e4de`

---

## 项目概览

**Understand Anything** 是一个开源工具，结合 LLM 智能与静态分析，为任意代码库生成交互式知识图谱 dashboard，帮助开发者快速理解项目结构与业务逻辑。

| 维度 | 内容 |
|------|------|
| **语言** | TypeScript、JavaScript、Markdown、YAML、Shell、Astro、JSON |
| **框架/工具** | React、Vite、Vitest、TailwindCSS v4、Zustand、React Flow、tree-sitter、pnpm、GitHub Actions |
| **仓库结构** | pnpm monorepo：`packages/core`（分析引擎）、`packages/dashboard`（可视化 UI）、`understand-anything-plugin/`（skills + agents） |

**核心工作流：** 运行 `/understand` → 多 agent 流水线扫描/分析/合并 → 输出 `knowledge-graph.json` → `/understand-dashboard` 打开交互式图谱。

---

## 架构分层

项目分为 **10 个逻辑层**，共覆盖 382 个文件级节点：

### 1. Core Engine（137 文件）

共享分析引擎：tree-sitter 解析、schema 校验、搜索、持久化、图谱组装。

**关键入口：**

- `packages/core/src/analyzer/graph-builder.ts` — 图谱构建
- `packages/core/src/analyzer/normalize-graph.ts` — 图谱规范化
- `packages/core/src/analyzer/layer-detector.ts` — 架构层检测
- `packages/core/src/analyzer/tour-generator.ts` — 导览生成

### 2. Dashboard UI（75 文件）

React + React Flow 交互式 dashboard，75% 图谱 + 360px 侧边栏布局。

**关键入口：**

- `packages/dashboard/src/main.tsx` — 应用启动
- `packages/dashboard/src/App.tsx` — 根组件
- `packages/dashboard/src/store.ts` — Zustand 全局状态
- `packages/dashboard/src/components/GraphView.tsx` — 主图谱视图
- `packages/dashboard/src/utils/layout.ts` — 布局算法

### 3. Plugin Skills & Agents（79 文件）

Skill 定义、Agent prompt 模板、编排脚本。

**Skills：** `/understand`、`/understand-dashboard`、`/understand-onboard`、`/understand-chat` 等  
**Agents：** `project-scanner`、`file-analyzer`、`architecture-analyzer`、`tour-builder`、`graph-reviewer` 等

**编排脚本（`skills/understand/`）：**

- `scan-project.mjs` — 文件扫描
- `extract-import-map.mjs` — import 解析
- `compute-batches.mjs` — 语义分批
- `extract-structure.mjs` — tree-sitter 结构提取
- `merge-batch-graphs.py` — 批次合并

### 4. Plugin Packaging（7 文件）

插件 manifest、构建配置、多平台集成（`.claude-plugin/`、`.cursor-plugin/`、`.copilot-plugin/`）。

### 5. Marketing Site（17 文件）

Astro 官网与 demo 页面（`homepage/`）。

### 6. Documentation（40 文件）

README、多语言文档（`READMEs/`）、`CLAUDE.md`、`CONTRIBUTING.md`。

### 7. Tooling & CI（6 文件）

- `install.sh` / `install.ps1` — 多平台一键安装
- `.github/workflows/ci.yml` — CI 流水线
- `.github/workflows/deploy-homepage.yml` — 官网部署

### 8. Tests（9 文件）

Vitest 测试，位于 `tests/skill/` 和 `packages/core/src/__tests__/`。

### 9. Configuration（7 文件）

根级 `package.json`、`pnpm-workspace.yaml`、`tsconfig.json`、各平台 plugin.json。

### 10. Repository Root（5 文件）

`eslint.config.mjs`、`vitest.config.ts`、`.npmrc` 等顶层工具配置。

---

## 关键概念

| 概念 | 说明 |
|------|------|
| **知识图谱** | JSON 文件，包含 nodes（文件/函数/类/配置等）、edges（imports/calls/contains 等）、layers、tour |
| **多 Agent 流水线** | Scan → Batch → Analyze → Merge → Architecture → Tour → Review → Save，7 个阶段 |
| **tree-sitter (WASM)** | 浏览器安全的静态解析，替代 native tree-sitter（darwin/arm64 + Node 24 兼容问题） |
| **语义分批** | `compute-batches.mjs` 按 import 社区将文件分组，最多 5 个并发 file-analyzer |
| **增量更新** | `fingerprints.json` + git diff 检测变更，仅重分析改动文件 |
| **Dashboard 安全** | 源码查看需 access token + 图谱路径 allowlist（`/file-content.json`） |
| **多平台插件** | 同一套 skills/agents 通过 `.cursor-plugin/`、`.claude-plugin/` 等自动发现 |

**高频标签：** `core`（137）、`dashboard`（75）、`skill`（66）、`component`（78）、`test`（49）

---

## 推荐学习路径（Guided Tour）

### Step 1 — 项目概览

阅读 `README.md` 和 `homepage/README.md`，了解多 agent 流水线与 dashboard 目标。

### Step 2 — Core 分析引擎

从 `packages/core/src/analyzer/` 入手，理解 tree-sitter 集成、schema 校验与图谱工具函数。

### Step 3 — Dashboard 体验

跟踪 `App.tsx` → `GraphView.tsx` → `store.ts`，理解 React Flow + Zustand + 侧边栏的组合方式。

### Step 4 — Understand Skill 流水线

阅读 `skills/understand/SKILL.md` 及 bundled scripts（`scan-project.mjs`、`compute-batches.mjs`、`merge-batch-graphs.py`）。

### Step 5 — Agent 定义

Review `agents/project-scanner.md`、`file-analyzer.md`、`architecture-analyzer.md`、`tour-builder.md`。

### Step 6 — 安装与多平台

查看 `install.sh`、`.cursor-plugin/plugin.json`，了解 Claude / Cursor / Copilot 等平台集成方式。

---

## 文件地图（按层精选）

### Core Engine

| 文件 | 作用 |
|------|------|
| `graph-builder.ts` | 从分析结果组装知识图谱 |
| `normalize-graph.ts` | 节点 ID、复杂度等规范化 |
| `layer-detector.ts` | 架构层识别逻辑 |
| `llm-analyzer.ts` | LLM 分析接口封装 |
| `tour-generator.ts` | 导览步骤生成 |

### Dashboard UI

| 文件 | 作用 |
|------|------|
| `main.tsx` | Vite 入口 |
| `App.tsx` | 根布局（图谱 + 侧边栏 + CodeViewer） |
| `store.ts` | Zustand 状态（选中节点、persona、filter 等） |
| `GraphView.tsx` | React Flow 主图谱 |
| `DomainGraphView.tsx` | 领域/业务逻辑子图 |
| `layout.ts` / `elk-layout.ts` | 节点布局算法 |
| `CodeViewer.tsx` | 底部源码查看器 |

### Plugin Pipeline

| 文件 | 作用 |
|------|------|
| `scan-project.mjs` | git ls-files 扫描 + 语言/分类检测 |
| `extract-import-map.mjs` | 跨语言 import 解析 |
| `compute-batches.mjs` | 语义社区分批 |
| `extract-structure.mjs` | tree-sitter 结构提取 |
| `build-fingerprints.mjs` | 增量更新指纹基线 |

### 根目录 & 工具

| 文件 | 作用 |
|------|------|
| `package.json` | monorepo 根配置 |
| `pnpm-workspace.yaml` | workspace 定义 |
| `install.sh` | macOS/Linux 多平台安装 |
| `CLAUDE.md` | 开发者约定与 gotchas |

---

## 复杂度热点（需谨慎区域）

以下文件标记为 **complex**，新人修改前建议先读测试和相关组件：

| 文件 | 层 | 说明 |
|------|-----|------|
| `GraphView.tsx` | Dashboard | 8 个函数，主图谱交互核心 |
| `App.tsx` | Dashboard | 6 个函数，根布局编排 |
| `store.ts` | Dashboard | 6 个 export，全局状态枢纽 |
| `layout.ts` | Dashboard | 11 个 export，布局工具集 |
| `DomainGraphView.tsx` | Dashboard | 领域子图渲染 |
| `CodeViewer.tsx` | Dashboard | 源码查看 + token 门控 |
| `NodeInfo.tsx` | Dashboard | 节点详情面板 |
| `ExportMenu.tsx` | Dashboard | 图谱导出 |
| `PathFinderModal.tsx` | Dashboard | 路径查找 |
| `elk-layout.ts` | Dashboard | ELK 布局集成 |

另有 **109 个 moderate** 复杂度文件，主要集中在 dashboard 组件和 core analyzer 模块。

---

## 本地开发速查

```bash
pnpm install
pnpm --filter @understand-anything/core build
pnpm --filter @understand-anything/skill build
pnpm test                          # 运行全部测试
pnpm dev:dashboard                 # 启动 dashboard
pnpm lint                          # ESLint
```

**注意：**

- Node.js ≥ 22，pnpm ≥ 10
- Dashboard 只能从 core 的 browser-safe 子路径导入（`./search`、`./types`、`./schema`）
- 知识图谱输出在 `.understand-anything/`，提交时排除 `intermediate/` 和 `diff-overlay.json`

---

## 更新此文档

当代码结构发生重大变化后，重新运行 `/understand` 生成最新知识图谱，再运行 `/understand-onboard` 刷新本指南。
