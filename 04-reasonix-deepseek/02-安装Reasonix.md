# 📦 安装 Reasonix

> 三种安装方式，选一个你最喜欢的。

---

## 🔗 下载来源

| 来源 | 链接 |
|------|------|
| **npm 包** | `npm i -g reasonix` |
| **Homebrew** | `brew install esengine/reasonix/reasonix` |
| **GitHub Releases（预编译包）** | [https://github.com/esengine/DeepSeek-Reasonix/releases](https://github.com/esengine/DeepSeek-Reasonix/releases) |
| **源码构建** | `git clone` + `make build` |

---

## 📦 方式一：npm 全局安装（推荐，所有平台通用）

> 这是官方首推的安装方式。npm 会自动下载对应你系统的预编译二进制。

### 前提：先装 Node.js

如果你还没装 Node.js（npm 是 Node.js 自带的）：

| 系统 | 怎么装 |
|------|--------|
| **所有平台** | 去 [https://nodejs.org](https://nodejs.org) 下载 LTS 版本，双击安装 |
| **macOS（Homebrew）** | `brew install node` |
| **Linux（apt）** | `sudo apt install nodejs npm` |

> ✅ 装好后在终端输入 `node --version` 和 `npm --version`，有版本号就表示装好了。

### 安装 Reasonix

```bash
npm i -g reasonix
```

- npm 会自动检测你的系统（Windows / macOS / Linux）和 CPU（Intel / Apple Silicon）
- 自动下载对应的预编译二进制
- 安装完成后，`reasonix` 命令全局可用

### 验证安装

```bash
reasonix --version
```

输出类似 `1.x.x` 就是装好了。

---

## 🍺 方式二：Homebrew（macOS / Linux）

```bash
brew install esengine/reasonix/reasonix
```

如果还没装 Homebrew，先去 [https://brew.sh](https://brew.sh) 按提示安装。

---

## 📥 方式三：GitHub Releases 下载预编译包

> 如果你不想装 Node.js，直接下载二进制文件。

1. 打开 [https://github.com/esengine/DeepSeek-Reasonix/releases](https://github.com/esengine/DeepSeek-Reasonix/releases)
2. 找到最新版本
3. 根据你的系统下载对应的文件：

| 系统 | 下载哪个 |
|------|----------|
| **Windows x64** | `reasonix_windows_amd64.zip` |
| **macOS Intel** | `reasonix_darwin_amd64.tar.gz` |
| **macOS Apple Silicon (M1/M2/M3)** | `reasonix_darwin_arm64.tar.gz` |
| **Linux x64** | `reasonix_linux_amd64.tar.gz` |
| **Linux ARM64** | `reasonix_linux_arm64.tar.gz` |

4. 解压后把 `reasonix`（Windows 是 `reasonix.exe`）放到 PATH 里的某个目录

### Windows 具体操作

1. 下载 `.zip` 文件并解压
2. 得到一个 `reasonix.exe`
3. 把它放到一个文件夹（比如 `C:\Tools\`）
4. 把这个文件夹加到系统 PATH：
   - 按 `Win` 键，输入「环境变量」
   - 点「编辑系统环境变量」→「环境变量」
   - 在「系统变量」里找到 `Path`，点编辑
   - 新建一行，填 `C:\Tools`
   - 确定保存

### macOS / Linux 具体操作

```bash
# 假设你下载解压后 reasonix 在 ~/Downloads 里
sudo mv ~/Downloads/reasonix /usr/local/bin/
sudo chmod +x /usr/local/bin/reasonix
```

---

## 🔨 方式四：从源码构建

```bash
git clone https://github.com/esengine/DeepSeek-Reasonix.git
cd DeepSeek-Reasonix
make build        # -> bin/reasonix(.exe)
make cross        # -> dist/ (所有平台)
```

需要 Go 1.21+。

---

## ⚙️ 安装后第一步：初始化配置

```bash
reasonix setup
```

这个命令会启动一个配置向导，帮你生成 `reasonix.toml` 配置文件。

完成后会在当前目录生成 `reasonix.toml`，内容大概长这样：

```toml
default_model = "deepseek-flash"

[[providers]]
name        = "deepseek-flash"
kind        = "openai"
base_url    = "https://api.deepseek.com"
model       = "deepseek-v4-flash"
api_key_env = "DEEPSEEK_API_KEY"
```

### 设置 API Key

```bash
# Windows (PowerShell)
$env:DEEPSEEK_API_KEY="sk-你的APIKey"

# macOS / Linux
export DEEPSEEK_API_KEY="sk-你的APIKey"
```

> 💡 还不知道怎么获取 API Key？下一步就讲。

---

## 🚀 启动

```bash
# 进入你的项目目录
cd your-project

# 启动 Reasonix
reasonix
```

首次启动后，输入 `/init` 来生成项目的 `AGENTS.md`（项目记忆文件），Reasonix 会分析你的项目结构并记录下来。

```bash
# 或者直接给一个任务
reasonix run "实现 main.go 里的 TODO"
reasonix run --model deepseek-pro "给这个函数写单元测试"

# 管道输入
echo "解释这段代码" | reasonix run
```

---

## 🖥️ Reasonix Desktop（桌面版，可选）

如果你更喜欢图形界面而不是终端，有第三方桌面客户端：

- **Reasonix Desktop**：[https://github.com/suply/reasonix-desktop](https://github.com/suply/reasonix-desktop)
- 基于 Electron + Vue 3

---

## 🧩 VS Code 插件（可选）

社区开发了一个 VS Code 插件，能一键启动 Reasonix：

- **VSCode DeepSeek Reasonix**：[https://github.com/pcbtool/vscode-deepseek-reasonix](https://github.com/pcbtool/vscode-deepseek-reasonix)
- 在 VS Code 扩展商店搜 `deepseek-reasonix`

---

> **👉 下一步：[注册 DeepSeek API 获取 Key →](./03-注册DeepSeek-API.md)**
