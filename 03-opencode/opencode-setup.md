# 🤖 OpenCode — 终端 AI 编程助手

> OpenCode 是一个运行在终端里的 AI 编程助手。你告诉它要做什么，它直接在你的项目里操作。

---

## 📌 重要提示

⚠️ **OpenCode 已于 2025 年 9 月归档（Archived）**，原作者将项目迁移到了新名字 **Crush**（由 Charm 团队继续开发）。

不过归档前的最后一个版本仍然可用，安装命令依然有效。本教程基于归档前的版本编写。

> 如果你想要最新的版本，请关注 Crush 项目。如果你只是想体验终端 AI 编程助手，用下面的命令安装 OpenCode 完全没问题。

---

## 🔗 相关网址

| 内容 | 链接 |
|------|------|
| **GitHub 开源仓库** | [https://github.com/opencode-ai/opencode](https://github.com/opencode-ai/opencode) |
| **新项目 Crush** | 关注 Charm 团队 |

---

## 📦 安装

### 方式一：官方安装脚本（推荐，所有平台通用）

```bash
# 安装最新版本
curl -fsSL https://raw.githubusercontent.com/opencode-ai/opencode/refs/heads/main/install | bash
```

### 方式二：Homebrew（macOS / Linux）

```bash
brew install opencode-ai/tap/opencode
```

### 方式三：Go 安装

```bash
go install github.com/opencode-ai/opencode@latest
```

### 方式四：Arch Linux（AUR）

```bash
# 使用 yay
yay -S opencode-ai-bin

# 使用 paru
paru -S opencode-ai-bin
```

### 方式五：从源码构建

```bash
git clone https://github.com/opencode-ai/opencode.git
cd opencode
go build -o opencode
./opencode
```

---

## ⚙️ 配置

OpenCode 的配置文件在：

- `~/.opencode.json`（Linux / Mac）
- `%USERPROFILE%\.opencode.json`（Windows）

或者在项目目录下放一个 `.opencode.json`。

### 最简配置（使用 DeepSeek）

```json
{
  "providers": {
    "openai": {
      "apiKey": "你的 DeepSeek API Key",
      "disabled": false
    }
  },
  "agents": {
    "coder": {
      "model": "deepseek-chat",
      "maxTokens": 5000
    }
  }
}
```

### 使用 OpenAI 的配置

```json
{
  "providers": {
    "openai": {
      "apiKey": "sk-xxx你的key",
      "disabled": false
    }
  }
}
```

### 环境变量方式（不用配置文件）

```bash
# OpenAI
export OPENAI_API_KEY="sk-xxx"

# Anthropic Claude
export ANTHROPIC_API_KEY="sk-ant-xxx"

# Google Gemini
export GEMINI_API_KEY="xxx"

# Groq
export GROQ_API_KEY="xxx"
```

---

## 🚀 使用

```bash
# 启动 OpenCode（进入交互界面）
opencode

# 指定工作目录
opencode -c /path/to/your/project

# 直接在命令行里提问（不进入交互界面）
opencode -p "解释一下这个项目的结构"

# 用 JSON 格式输出
opencode -p "这段代码有什么问题" -f json

# 调试模式
opencode -d
```

---

## 🎮 键盘快捷键

| 快捷键 | 干什么 |
|--------|--------|
| `Ctrl+C` | 退出 |
| `Ctrl+N` | 新建会话 |
| `Ctrl+K` | 命令对话框 |
| `Ctrl+O` | 切换模型 |
| `Ctrl+A` | 切换会话 |
| `Ctrl+E` | 打开外部编辑器写消息 |
| `Ctrl+S` | 发送消息 |
| `Ctrl+X` | 取消当前操作 |
| `Esc` | 关闭弹窗 / 返回 |
| `i` | 聚焦编辑器 |

---

## 🛠️ AI 可以用的工具

OpenCode 内置了这些工具，AI 可以自己调用：

| 工具 | 干什么 |
|------|--------|
| `bash` | 执行终端命令 |
| `view` | 读取文件内容 |
| `write` | 写入文件 |
| `edit` | 修改文件 |
| `glob` | 按模式搜索文件 |
| `grep` | 搜索文件内容 |
| `fetch` | 获取网页内容 |
| `agent` | 派生子任务 |

---

## 📊 OpenCode vs Reasonix 怎么选

| 对比 | OpenCode | Reasonix |
|------|----------|----------|
| 定位 | 通用终端 AI 编程助手 | DeepSeek 深度优化的 AI 编程 Agent |
| 模型支持 | OpenAI / Claude / Gemini / Groq 等多种 | 主打 DeepSeek，兼容 OpenAI 格式 |
| 安装 | Go 二进制 | `npm i -g reasonix` |
| 状态 | 已归档（迁移到 Crush） | 活跃开发中 |
| 适合谁 | 想用多种模型的用户 | 主要用 DeepSeek 的用户 |

> 💡 如果你主要使用 DeepSeek，建议直接装 Reasonix。如果想同时尝试多个模型，OpenCode 更好。

---

> **👉 下一步：[认识 Reasonix →](../04-reasonix-deepseek/reasonix-intro.md)**
