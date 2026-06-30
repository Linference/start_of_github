# 🧠 Reasonix 是什么

> Reasonix 是一个为 DeepSeek 模型深度优化的**终端 AI 编程 Agent**。你在终端里跟它说话，它直接帮你写代码、改文件、跑命令。

---

## 🔗 关键链接

| 内容 | 链接 |
|------|------|
| **GitHub 开源仓库** | [https://github.com/esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix) |
| **官方文档网站** | [https://reasonix.io](https://reasonix.io) |
| **Discord 社区** | [https://discord.gg/XF78rEME2D](https://discord.gg/XF78rEME2D) |
| **npm 包** | `npm i -g reasonix` |
| **GitHub Releases（预编译包）** | [https://github.com/esengine/DeepSeek-Reasonix/releases](https://github.com/esengine/DeepSeek-Reasonix/releases) |

---

## 🎯 它为什么特别

### 1. 为 DeepSeek 深度优化

Reasonix 不是通用的 AI 助手，它**专门为 DeepSeek 的 API 调优**：

- **前缀缓存优化**：DeepSeek 的 API 有前缀缓存机制，Reasonix 的上下文管理方式最大化利用这个特性，让长对话的 Token 成本大幅降低
- 你可以开着一个会话一直跑，不用担心成本飙升

### 2. 单文件二进制

安装后就是一个**静态编译的 Go 二进制文件**，没有依赖。拷贝到任何地方都能跑。

### 3. 插件驱动

通过 MCP（Model Context Protocol）协议，可以连接外部工具。社区已经有很多 Skills 插件。

### 4. 双模型协作

可以同时跑两个模型（执行者 + 计划者），各自在独立的缓存稳定的会话中工作。

---

## 📊 核心架构

```
┌─────────────────────────────────────────┐
│              reasonix.toml              │  ← 配置文件（TOML 格式）
│   providers / agents / tools / plugins   │
├─────────────────────────────────────────┤
│             Reasonix Core               │  ← Go 编译的二进制
│                                         │
│  ┌─────────┐  ┌──────────┐             │
│  │ 执行模型  │  │  计划模型  │ (可选)      │
│  └────┬────┘  └────┬─────┘             │
│       │            │                    │
│  ┌────┴────────────┴─────┐             │
│  │    DeepSeek API       │             │
│  │  (或兼容 OpenAI 的 API) │             │
│  └───────────────────────┘             │
│                                         │
│  ┌───────────────────────┐             │
│  │  MCP 插件（外部工具）    │             │
│  └───────────────────────┘             │
└─────────────────────────────────────────┘
```

---

## 🆚 Reasonix vs OpenCode vs Claude Code

| 对比维度 | Reasonix | OpenCode | Claude Code |
|----------|----------|----------|-------------|
| **主打模型** | DeepSeek | 多模型（OpenAI/Claude/Gemini） | Claude |
| **安装方式** | `npm i -g reasonix` | `brew install` / `go install` | `npm i -g @anthropic-ai/claude-code` |
| **配置文件** | `reasonix.toml` | `.opencode.json` | Claude 配置 |
| **前缀缓存** | ✅ 深度优化 | ❌ | ❌ |
| **双模型** | ✅ 执行者+计划者 | ❌ | ❌ |
| **插件系统** | MCP + Skills | MCP + 自定义命令 | MCP |
| **Star 数** | 25.5k | 13.1k（已归档） | — |
| **许可证** | MIT | MIT | 商业 |

---

## ⚡ 支持的模型

虽然主打 DeepSeek，但 Reasonix 也支持任何**兼容 OpenAI API 格式**的服务：

- ✅ **DeepSeek V4**（默认推荐）
- ✅ **DeepSeek V3**
- ✅ **DeepSeek R1**
- ✅ 任何 OpenAI 兼容 API（Ollama 本地模型、其他云服务等）

---

## 🏗️ 技术栈

| 维度 | 说明 |
|------|------|
| **语言** | Go（1.0 版本重写，之前是 TypeScript） |
| **默认分支** | `main-v2`（Go 版本） |
| **编译** | `CGO_ENABLED=0`，纯静态二进制 |
| **支持平台** | macOS、Linux、Windows（amd64 + arm64） |
| **代码签名** | Windows 版本通过 SignPath 基金会签名 |

---

> **👉 下一步：[安装 Reasonix →](./reasonix-install.md)**
