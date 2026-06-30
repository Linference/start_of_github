# 🌍 用 GitHub Pages 免费部署网站

> 把你的 `.md` 文件变成**公开网站**，完全免费，不用买服务器。

---

## 🎯 GitHub Pages 是什么

GitHub 提供的**免费静态网站托管服务**。你把 HTML / Markdown 文件推送到仓库，它就自动生成一个网站。

**网址格式：** `https://你的用户名.github.io/仓库名/`

> 💡 你的 `start_of_github` 教程仓库可以变成：`https://Linference.github.io/start_of_github/`

---

## 🚀 三步部署

### 第一步：进入设置

打开你的仓库 → 顶部 **⚙️ Settings** 标签 → 左侧 **Pages**

### 第二步：配置 Pages

```
  Build and deployment
  ┌────────────────────────────────────────────┐
  │  Source:  Deploy from a branch  ▼          │
  │  Branch:  main  ▼    / (root)  ▼   [Save]  │
  └────────────────────────────────────────────┘
```

1. **Source**：选 `Deploy from a branch`
2. **Branch**：选 `main`，目录选 `/ (root)`（根目录）
3. 点 **[Save]**

### 第三步：等待部署

保存后，页面上方显示：

```
  🟢 Your site is live at https://Linference.github.io/start_of_github/
```

等 1-2 分钟，点链接就能看到你的网站了！

---

## 📄 GitHub Pages 会自动渲染什么

| 文件 | 效果 |
|------|------|
| `README.md` | 自动变成首页 |
| `xxx.md` | 渲染成 HTML 网页（需要 Jekyll 主题支持，或有 `index.md` 导航） |
| `index.html` | 如果有这个文件，优先用它当首页 |

---

## 🎨 让你的 Pages 更好看

### 方法一：选一个 Jekyll 主题（最简单）

1. 仓库 Settings → Pages
2. 点 **Theme Chooser**（主题选择器）
3. 选一个喜欢的主题
4. GitHub 会自动生成 `_config.yml` 文件
5. 等一分钟，你的网站就穿上皮肤了

### 方法二：手动写 `_config.yml`

在仓库根目录创建 `_config.yml`：

```yaml
title: Start of GitHub
description: 从零开始的开发者工具链教程
theme: jekyll-theme-minimal
```

推送到 GitHub，等部署完成。

### 方法三：写一个 `index.md` 当导航

GitHub Pages 用 Jekyll 渲染，`.md` 文件都会变成网页。写一个 `index.md` 作为导航首页：

```markdown
---
title: Start of GitHub 教程
---

# 🚀 Start of GitHub

## 📖 目录

- [快速安装 VS Code](./00-quickstart/install-vscode)
- [安装 Git](./00-quickstart/install-git)
- [认识 GitHub 网站](./02-github/github-overview)
- [创建第一个仓库](./02-github/first-repo)
```

> ⚠️ 链接里不要写 `.md` 后缀，因为 Jekyll 会把 `.md` 转成 `.html`。

---

## 🔧 常见问题

| 问题 | 解决 |
|------|------|
| 404 Not Found | 等 1-2 分钟再试，部署需要时间 |
| 页面样式不对 | 检查 `_config.yml` 里的 `theme` 名称正确 |
| 想看部署状态 | Settings → Pages 页面顶部，或者仓库的 Actions 标签 |
| 链接点了是 404 | Jekyll 链接不带 `.md` 后缀，改成 `/路径/文件名` 格式 |
| 想用自己的域名 | Settings → Pages → Custom domain（需要域名服务商配置） |

---

## 🎯 你的教程仓库效果

部署完成后，打开 `https://你的用户名.github.io/仓库名/`，别人不用装任何东西就能在浏览器里看你的教程。配合 `index.md` 做导航目录，就是一个完整的在线教程网站。

---

> **👉 下一步：[安装 OpenCode →](../03-opencode/opencode-setup.md)**

> 📌 GitHub 篇到此结束。你已经会 clone、commit、push、branch、PR、Issues、Pages 了！
