# 🔄 克隆、提交、推送 — 本地 ↔ GitHub 同步

> 这一篇是整个 GitHub 工作流的**核心**。学会这三个操作，你就能用 GitHub 了。

---

## 📊 完整流程图

```
  GitHub（远程）              你的电脑（本地）
  ┌──────────┐               ┌──────────┐
  │          │               │          │
  │  仓库     │  ←─ clone ──  │  工作目录  │  ① 克隆：下载到本地
  │          │               │    ↓     │
  │          │               │  git add  │  ② 暂存：告诉 Git 哪些文件要存档
  │          │               │    ↓     │
  │          │               │ git commit│  ③ 提交：拍快照，存档
  │          │               │    ↓     │
  │  仓库     │  ←── push ──  │  本地仓库  │  ④ 推送：上传到 GitHub
  │          │               │          │
  │  仓库     │  ── pull ──▶  │  本地仓库  │  ⑤ 拉取：下载别人的更新
  └──────────┘               └──────────┘
```

---

## ① 克隆（Clone）— 把 GitHub 上的仓库下载到本地

### 拿到克隆地址

打开你的仓库首页，点绿色的 **`[Code ▼]`** 按钮：

```
   Clone
   ┌────────────────────────────────┐
   │  HTTPS  │  SSH  │  GitHub CLI  │  ← 选 HTTPS
   │  ┌──────────────────────────┐  │
   │  │ https://github.com/你的   │  │  ← 复制这个链接
   │  │ 用户名/仓库名.git         │  │
   │  └──────────────────────────┘  │
   │  [📋 复制按钮]                  │
   └────────────────────────────────┘
```

点 `📋` 复制链接。

### 在终端里克隆

打开 VS Code 终端（`` Ctrl+` ``），输入：

```bash
git clone https://github.com/你的用户名/仓库名.git
```

**示例：**

```bash
git clone https://github.com/Linference/start_of_github.git
```

输出：

```
Cloning into 'start_of_github'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```

### 用 VS Code 打开

```bash
cd start_of_github     # 进入仓库文件夹
code .                 # 用 VS Code 打开
```

---

## ② 修改文件 → 暂存 → 提交（Add + Commit）

假设你改了一下 `README.md`：

### 方式一：VS Code 图形化操作（推荐新手用）

1. 按 `Ctrl+Shift+G` 打开 Git 面板
2. 看到 `README.md` 在「更改」下，标着 `M`
3. 点文件旁边的 **`[+]`**（暂存）
4. 在上方消息框输入提交信息：`在 README 中添加了一行说明`
5. 点 **`[提交]`** 按钮

### 方式二：命令行

```bash
git add README.md              # 暂存这个文件
git commit -m "在 README 中添加了一行说明"   # 提交
```

---

## ③ 推送（Push）— 上传到 GitHub

### 方式一：VS Code

点 Git 面板底部出现的 **`[同步更改]`** 按钮。

### 方式二：命令行

```bash
git push
```

第一次推送可能会让你登录。有两种方式：

| 方式 | 说明 |
|------|------|
| **浏览器弹窗登录** | 推荐！会自动弹出浏览器让你授权 |
| **Personal Access Token** | 传统方式，需要在 GitHub 设置里生成一个 Token 当密码用 |

> 💡 现在 GitHub 默认会用浏览器授权方式，跟着提示点就行。

---

## ④ 拉取（Pull）— 下载 GitHub 上的更新

> 如果 GitHub 网页上有人改了东西（或者你自己在网页上改了），本地需要「拉取」同步。

### 方式一：VS Code

点 `...` → **拉取、推送** → **拉取**。

### 方式二：命令行

```bash
git pull
```

---

## 🔁 日常工作的完整循环

每次改代码都走这个循环：

```
  ① git pull          ← 先拉取最新代码（避免冲突）
  ② 写代码 / 改文档     ← 在 VS Code 里干活
  ③ git add .          ← 暂存所有修改
  ④ git commit -m "..." ← 提交，写上做了什么
  ⑤ git push           ← 推送到 GitHub
```

> ⚠️ **重要习惯：每次开始工作前先 `git pull`！** 否则容易跟别人的修改冲突。

---

## 📊 查看状态和历史

```bash
git status          # 看看当前有什么改动还没暂存 / 还没提交
git log --oneline   # 看提交历史（一行一条）
```

VS Code 里：
- Git 面板直接显示改动状态
- 安装 **Git History** 扩展能看到漂亮的提交历史图

---

## 🧪 来练一下

1. `git clone` 你的测试仓库到本地
2. 用 VS Code 打开 `README.md`，加一行 `## 测试修改`
3. 按 `Ctrl+Shift+G`，暂存 + 提交 + 推送
4. 去 GitHub 刷新页面，看到你的修改了吗？

---

## ❓ 常见错误

| 错误 | 原因 | 解决 |
|------|------|------|
| `fatal: not a git repository` | 你不在 Git 仓库文件夹里 | `cd` 到正确的文件夹 |
| `fatal: unable to access ... 403` | 没有权限（可能是别人的私有仓库） | 确认仓库地址正确 |
| `error: failed to push ... Updates were rejected` | GitHub 上有你没拉取的更新 | 先 `git pull` 再 `git push` |
| `Please tell me who you are` | 还没配置用户名邮箱 | 回去看 [安装 Git 篇](../00-quickstart/install-git.md) |

---

> **👉 下一步：[分支和 Pull Request →](./branch-and-pr.md)**
