# 📝 安装 Obsidian

Obsidian 是一个**本地 Markdown 笔记软件**，最著名的功能是「双向链接」和「关系图谱」—— 让你的笔记像神经元一样连接起来。

> 本教程不仅用它写个人笔记，还会用它存 Reasonix 的 Skills，作为你的「第二大脑」。

---

## 📥 下载地址

**官网：**[https://obsidian.md/](https://obsidian.md/)

打开后直接点大大的 **Download** 按钮，网站会自动识别你的系统。

---

## 🪟 Windows 安装

1. 打开 [https://obsidian.md/](https://obsidian.md/)
2. 点击 **Download for Windows**
3. 下载完成后双击 `Obsidian-xxx.exe`
4. 一路下一步，安装完成

---

## 🍎 macOS 安装

1. 打开 [https://obsidian.md/](https://obsidian.md/)
2. 点击 **Download for macOS**
3. 下载完成后打开 `.dmg` 文件
4. 把 Obsidian 图标拖进「应用程序」文件夹

---

## 🐧 Linux 安装

### AppImage（推荐）

1. 打开 [https://obsidian.md/](https://obsidian.md/)
2. 点 **Download for Linux**（下载 `.AppImage` 文件）
3. 右键文件 → 属性 → 权限 → 勾选「允许作为程序执行」
4. 双击运行

### Snap

```bash
sudo snap install obsidian --classic
```

### Flatpak

```bash
flatpak install flathub md.obsidian.Obsidian
```

---

## 🚀 首次启动

1. 打开 Obsidian
2. 点击 **「创建新仓库」（Create new vault）**
3. 给你的仓库取个名字，比如 `我的知识库`
4. 选一个存放位置（建议放在一个你不会随便移动的文件夹）
5. 点 **「创建」**

进入 Obsidian 后你会看到：

```
┌──────────────────────────────────────────┐
│ 📁 文件列表（左侧边栏）                      │
│    └── 你的所有 .md 文件                    │
│                                           │
│ 📝 编辑区（中间）                           │
│    └── 写笔记的地方                         │
│                                           │
│ 🔗 反向链接（右侧边栏）                      │
│    └── 哪些笔记提到了当前这个笔记              │
└──────────────────────────────────────────┘
```

---

## 🧩 推荐第一个设置

打开 **设置**（左下角齿轮图标）→ **编辑器**，把下面这个打开：

- ✅ **显示行号**
- ✅ **缩进指引线**

然后去 **外观**，选一个你喜欢的主题（默认就很够用）。

---

## 🎯 Obsidian 和个人文件夹的关系

关键概念：**Obsidian 就是一个 Markdown 文件浏览器 + 编辑器。**

你的「仓库（Vault）」就是硬盘上一个普通的文件夹，里面就是一堆 `.md` 文件。这意味着：

- 你可以用 VS Code 打开同一个文件夹来编辑
- 你可以把文件夹放在 OneDrive / iCloud / 坚果云里自动同步
- 文件完完全全是你的，不依赖 Obsidian 的服务器

---

> **👉 下一步：[认识 VS Code 界面 →](../01-vscode/interface.md)**

> 📌 快速安装篇到此结束。现在你已经装好了 VS Code、Git、Obsidian，可以开始学习使用了！
