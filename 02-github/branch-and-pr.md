# 🌿 分支和 Pull Request

> 分支（Branch）和 Pull Request（PR）是 GitHub 协作的灵魂。学完这篇，你就能和别人一起写代码了。

---

## 🌿 什么是分支

**分支就是一条「平行时间线」。**

```
main（主分支）:    ● ─── ● ─── ● ─── ● ─── ●
                         ↘
feature（功能分支）:        ● ─── ● ─── ●
                                   ↘
                                  合并回去
```

- **main** 分支：正式的、可用的版本（以前叫 master，现在 GitHub 默认叫 main）
- **feature 分支**：你在上面做实验、开发新功能，不影响 main

> 💡 **类比**：main 是正本，分支是复印件。你在复印件上乱涂乱画，正本不受影响。画满意了再把复印件的内容合并到正本。

---

## 🎯 为什么需要分支

不用分支的工作方式：
```
你直接在 main 上改 → 改了一半发现改坏了 → 😱 回不去了
```

用分支的工作方式：
```
你新建一个分支 → 在上面随便折腾 → 
  改好了 → 合并到 main ✅
  改坏了 → 删掉分支，main 不受影响 ✅
```

---

## 🌱 创建分支

### 方式一：VS Code

看 VS Code 左下角状态栏：

```
  🌿 main  ← 点这里
```

点它，然后选 **「创建新分支」**，输入分支名（比如 `add-tutorial`），回车。

### 方式二：命令行

```bash
git checkout -b add-tutorial   # 创建并切换到新分支
```

---

## 🔀 在分支上工作

切换到新分支后，**正常改代码、提交就行**。这些提交只会记录在这个分支上，main 不受影响。

```bash
# 确保在新分支上
git branch          # 看当前在哪个分支，前面有 * 的就是

# 正常提交
git add .
git commit -m "添加了新教程"
git push            # 第一次推送新分支可能需要：
                   # git push --set-upstream origin add-tutorial
```

---

## 📤 Pull Request（PR）— 请求合并

> 你的分支改好了，想合并到 main？发起一个 **Pull Request**。

### 在 GitHub 网页上操作

**方法一：推送后 GitHub 会自动提示**

推完分支后去 GitHub，仓库首页会看到黄色的提示条：

```
  ┌──────────────────────────────────────────────┐
  │  add-tutorial had recent pushes less than    │
  │  a minute ago              [Compare & pull   │
  │                             request] 绿色按钮  │
  └──────────────────────────────────────────────┘
```

点绿色按钮就行。

**方法二：手动创建**

1. 仓库首页 → `🔀 Pull requests` 标签
2. 点绿色的 **[New pull request]** 按钮
3. 选择：
   - **base**: `main`（要合并到哪）
   - **compare**: `add-tutorial`（你改的分支）
4. GitHub 会展示**改了什么**（Diff）
5. 点 **[Create pull request]**
6. 写标题和描述，说明你做了什么
7. 点 **[Create pull request]**

---

## 📝 PR 怎么写

```
  标题：添加 VS Code 快捷键速查表

  描述：
  ## 做了什么
  - 新增了 `shortcuts-cheatsheet.md` 文件
  - 列出了 Windows、Mac 两套快捷键
  - 在 README 中加了链接

  ## 截图 / 预览
  （如果有界面改动，放截图）

  ## 关联 Issue
  Closes #3
```

> 💡 `Closes #3` 的意思是：这个 PR 合并后，第 3 号 Issue 自动关闭。

---

## ✅ 合并 PR（Merge）

如果你是仓库的管理员：

1. 打开 PR 页面
2. 检查改了什么（Files changed 标签）
3. 如果没问题，点绿色的 **[Merge pull request]** 按钮
4. 点 **[Confirm merge]**
5. （可选）删掉已经合并的分支

合并后：
- 分支的修改进入了 main
- PR 页面显示 `Merged`（已合并）
- 如果没有自动关闭，Issue 会被关闭

---

## 🔄 合并后更新本地

PR 在 GitHub 上合并后，**你的本地 main 还没有这些更新**。需要拉取：

```bash
git checkout main      # 切换到 main 分支
git pull               # 拉取最新代码（包含刚才合并的 PR）
```

---

## 🧪 一个完整的分支 + PR 练习

### 场景：你给 `start_of_github` 仓库加一篇教程

```bash
# 1. 确保在 main 分支，拉取最新代码
git checkout main
git pull

# 2. 创建新分支
git checkout -b add-obsidian-tutorial

# 3. 写教程（在 VS Code 里创建 05-obsidian/xxx.md）
# ...

# 4. 提交
git add .
git commit -m "添加 Obsidian 教程"
git push --set-upstream origin add-obsidian-tutorial

# 5. 去 GitHub → 创建 Pull Request
# 6. 管理员审核 → 合并
# 7. 切回 main，拉取更新
git checkout main
git pull
```

---

## 🚨 合并冲突（Merge Conflict）

> 这是 Git 最让人头疼的地方，但理解了就不怕。

### 什么时候会发生冲突

两个人**同时改了同一个文件的同一行**，Git 不知道该选哪一个。

```
你改了 README.md 的第 10 行：  ## 内容A
别人也改了 README.md 的第 10 行：## 内容B

→ 冲突！Git 让你来决定保留哪一个。
```

### VS Code 怎么解决

冲突发生时，文件会变成：

```
<<<<<<< HEAD
## 这是你的修改
=======
## 这是别人的修改
>>>>>>> main
```

VS Code 会高亮这些冲突，并给你按钮：

```
  [Accept Current]  |  [Accept Incoming]  |  [Accept Both]  |  [Compare Changes]
     保留你的             保留别人的             两个都保留          并排对比
```

选一个，保存文件，然后：

```bash
git add .
git commit -m "解决合并冲突"
git push
```

---

## 🎯 分支命名习惯

| ✅ 好的命名 | 场景 |
|------------|------|
| `add-readme-tutorial` | 添加内容 |
| `fix-login-bug` | 修 Bug |
| `update-install-docs` | 更新文档 |
| `feature/dark-mode` | 新功能 |
| `docs/github-setup` | 文档相关 |

---

> **👉 下一步：[用 Issues 管理任务 →](./issues-and-project.md)**
