# 🔌 VS Code 必装扩展

> 扩展（Extension）就是 VS Code 的「插件」。装了扩展，VS Code 就能读更多格式的文件、变得更顺手。

---

## 📦 怎么装扩展

打开 VS Code，看**左侧活动栏**（最左边那排图标），找到这个：

```
┌────┐
│ 📁 │  文件
│ 🔍 │  搜索
│ 🕊️ │  源代码管理
│ 🐞 │  运行和调试
│ ▓▓▓ │  扩展 ← 点这个！（由四个小方块组成的图标）
└────┘
```

或者直接按快捷键：
- **Windows / Linux**：`Ctrl+Shift+X`
- **macOS**：`Cmd+Shift+X`

在搜索框里输入扩展名称，点 **Install（安装）** 就行了。

---

## ⭐ 必装扩展清单

### 1️⃣ Markdown Preview Mermaid Support

| 项目 | 内容 |
|------|------|
| **扩展 ID** | `bierner.markdown-mermaid` |
| **干什么** | 让 VS Code 的 Markdown 预览能渲染 Mermaid 图表 |
| **为什么要装** | 本教程里有很多流程图，没这个扩展你看不到 |
| **怎么装** | 扩展商店搜 `Markdown Preview Mermaid Support` |

---

### 2️⃣ Markdown All in One

| 项目 | 内容 |
|------|------|
| **扩展 ID** | `yzhang.markdown-all-in-one` |
| **干什么** | Markdown 快捷键、自动目录、预览增强 |
| **为什么要装** | 写 `.md` 文件的瑞士军刀 |
| **怎么装** | 扩展商店搜 `Markdown All in One` |

---

### 3️⃣ Office Viewer (Markdown Editor)

| 项目 | 内容 |
|------|------|
| **扩展 ID** | `cweijan.vscode-office` |
| **干什么** | 在 VS Code 里直接看 **Word (.docx)、Excel (.xlsx)、PPT (.pptx)、PDF** |
| **为什么要装** | 一个扩展搞定所有办公文件，不用装 Office 也能看 |
| **怎么装** | 扩展商店搜 `Office Viewer` |

> ⚠️ **注意**：这个扩展可以「查看」Office 文件，但不能「编辑」。编辑还是需要用 Microsoft Office 或 WPS。

---

### 4️⃣ vscode-pdf

| 项目 | 内容 |
|------|------|
| **扩展 ID** | `tomoki1207.pdf` |
| **干什么** | 在 VS Code 里直接查看 PDF 文件 |
| **为什么要装** | 看 PDF 文档不用切换窗口 |
| **怎么装** | 扩展商店搜 `vscode-pdf` |

> 💡 如果你已经装了上面的 Office Viewer，它也能看 PDF，这个可以不装。两个选一个就行。

---

### 5️⃣ GitHub Markdown Preview

| 项目 | 内容 |
|------|------|
| **扩展 ID** | `bierner.github-markdown-preview` |
| **干什么** | 让 VS Code 的 Markdown 预览看起来和 GitHub 一样 |
| **为什么要装** | 你写的 `.md` 在 VS Code 里预览是什么样，上传到 GitHub 就是什么样 |
| **怎么装** | 扩展商店搜 `GitHub Markdown Preview` |

---

### 6️⃣ Chinese (Simplified) Language Pack（可选）

| 项目 | 内容 |
|------|------|
| **扩展 ID** | `MS-CEINTL.vscode-language-pack-zh-hans` |
| **干什么** | 把 VS Code 界面变成中文 |
| **要不要装** | 新手友好，但学编程建议用英文界面 |
| **怎么装** | 扩展商店搜 `Chinese` |

---

## 🎯 最小必装组合

如果你懒得全装，至少装这 3 个：

1. **Markdown All in One** — 读/写 `.md` 的核心扩展
2. **Office Viewer** — 读 `.docx` / `.pptx` / `.xlsx` / `.pdf`
3. **Markdown Preview Mermaid Support** — 看流程图

---

## ✅ 验证：打开本仓库的 README.md 预览

1. 在 VS Code 里打开本仓库（文件 → 打开文件夹 → 选 `start_of_github` 文件夹）
2. 在左侧文件列表里点 `README.md`
3. 按 `Ctrl+K V`（Windows/Linux）或 `Cmd+K V`（Mac）打开预览
4. 你应该看到漂亮的格式化文本，而不是一堆 `#` `*` `[链接]` 符号

---

> **👉 下一步：[安装 Git →](./install-git.md)**
