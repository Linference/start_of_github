# 🔧 安装 Git

Git 是一个**版本控制工具**，用来跟踪你对文件的每次修改。它是和 GitHub 配合使用的基石。

> 简单理解：Git 是你的「时光机」+「存档管理器」，GitHub 是云端的存档仓库。

---

## 📥 下载地址

**官网：** [https://git-scm.com/downloads](https://git-scm.com/downloads)

打开后选你的操作系统。

---

## 🪟 Windows 安装

1. 打开 [https://git-scm.com/downloads/win](https://git-scm.com/downloads/win)
2. 一般会自动开始下载，没开始的话点 **Click here to download**
3. 下载完成后双击 `Git-xxx-64-bit.exe`

**安装过程中的选项（一路下一步也可以，但建议看这个）：**

| 步骤 | 建议选择 | 为什么 |
|------|----------|--------|
| 选择编辑器 | **选 VS Code**（如果已经装了） | 以后 Git 需要输入文字时会打开 VS Code |
| 调整 PATH 环境 | 选 **Git from the command line and also from 3rd-party software**（推荐项） | 让你在终端里能直接打 `git` |
| HTTPS 传输后端 | 选 **Use the OpenSSL library**（默认） | 不用改 |
| 行结束符转换 | 选 **Checkout Windows-style, commit Unix-style**（默认） | 不用改 |
| 终端模拟器 | 选 **Use MinTTY**（默认） | 不用改 |
| 其他 | 全部默认，一路下一步 | |

---

## 🍎 macOS 安装

### 方法一：官网下载（推荐）

1. 打开 [https://git-scm.com/downloads/mac](https://git-scm.com/downloads/mac)
2. 下载 `.dmg` 文件，双击安装

### 方法二：终端里装

打开「终端」输入：

```bash
xcode-select --install
```

会弹窗提示安装 Command Line Tools，点「安装」就行（里面包含 Git）。

### 方法三：Homebrew（如果你装了 Homebrew）

```bash
brew install git
```

---

## 🐧 Linux 安装

### Ubuntu / Debian

```bash
sudo apt update
sudo apt install git
```

### Fedora

```bash
sudo dnf install git
```

### Arch

```bash
sudo pacman -S git
```

---

## ⚙️ 安装后必须做的配置

装完 Git **第一件事**：告诉 Git 你是谁。每次提交代码都会附带这个信息。

打开终端（Windows 的 `Git Bash` 或命令提示符、Mac 的「终端」、Linux 终端都可以），输入：

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱@example.com"
```

**示例：**

```bash
git config --global user.name "Zhang San"
git config --global user.email "zhangsan@gmail.com"
```

> ⚠️ **邮箱必须和你注册 GitHub 时用的邮箱一致！** 否则 GitHub 上不会显示你的贡献记录。

---

## ✅ 验证安装

终端里输入：

```bash
git --version
```

输出类似 `git version 2.43.0` 就是装好了。

再确认一下配置：

```bash
git config --global user.name
git config --global user.email
```

应该分别输出你刚才设置的名字和邮箱。

---

## 🎯 Git 核心概念速览

用一张图理解 Git 的工作流程：

```
你的电脑（本地）                          GitHub（远程）

  工作目录                                  
    │                                       
    │  git add （把修改加入「暂存区」）        
    ▼                                       
  暂存区                                    
    │                                       
    │  git commit （拍一张快照，存档）         
    ▼                                       
  本地仓库  ──── git push ────▶  远程仓库    
  本地仓库  ◀─── git pull ────  远程仓库     
```

- **工作目录**：你正在改的文件夹
- **暂存区**：你告诉 Git 「这些文件我要存档」
- **本地仓库**：存档在你自己电脑上
- **远程仓库**：上传到 GitHub 的云端存档

---

> **👉 下一步：[安装 Obsidian →](./install-obsidian.md)**
