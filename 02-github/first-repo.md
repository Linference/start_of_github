# 🎯 创建第一个 GitHub 仓库

> 仓库（Repository，简称 Repo）就是 GitHub 上存代码的地方。相当于一个云端的项目文件夹。

---

## 🏗️ 在 GitHub 网页上创建

### 第一步：进入创建页面

点右上角的 **`[+]`** → **`New repository`**。

或者直接访问：[https://github.com/new](https://github.com/new)

### 第二步：填写信息

```
┌────────────────────────────────────────────────┐
│  Create a new repository                       │
│                                                │
│  Owner: 你的用户名  /  ___________________       │  ← 仓库名
│                  仓库名（英文，建议用短横线连接）    │
│                                                │
│  Description (optional)                        │
│  ┌────────────────────────────────────────┐   │  ← 描述（可选但建议写）
│  │ 一个用来练习 GitHub 的测试仓库            │   │
│  └────────────────────────────────────────┘   │
│                                                │
│  🔵 Public    ⚪ Private                        │  ← 公开还是私密
│                                                │
│  ☑️ Add a README file                          │  ← 强烈建议勾选！
│  ☐ Add .gitignore                              │
│  ☐ Choose a license                            │
│                                                │
│         [Create repository] 绿色按钮            │
└────────────────────────────────────────────────┘
```

### 各项说明

| 选项 | 怎么填 |
|------|--------|
| **仓库名** | 英文，用 `-` 连接单词，比如 `my-first-repo`。**不要用中文！** |
| **描述** | 一句话说清楚这个仓库是干什么的。可选，但建议写 |
| **Public / Private** | Public = 全世界都能看；Private = 只有你和被邀请的人能看。新手练习选 **Public** 就行 |
| **Add a README file** | ✅ **一定要勾选！** 这个文件就是仓库首页显示的内容 |
| **.gitignore** | 新手现在不管 |
| **License** | 新手现在不管 |

### 第三步：点击 Create repository

点绿色按钮，仓库创建完成！

---

## 📄 你刚刚创建了什么

访问 `https://github.com/你的用户名/仓库名`，你会看到：

- **README.md** — 仓库首页的介绍文字（现在只有仓库名）
- **1 commit** — GitHub 帮你做了第一次提交

---

## ✏️ 在线编辑 README.md

1. 在仓库首页，点击 `README.md` 文件
2. 点右上角的 **✏️ 铅笔图标**（Edit this file）
3. 把内容改成：

```markdown
# 我的第一个仓库

这是我的第一个 GitHub 仓库，用来练习。

## 我在学什么

- Git 和 GitHub 的基本操作
- Markdown 格式
- VS Code 编辑
```

4. 页面底部：

```
  Commit changes
  ┌────────────────────────────────────────┐
  │ 更新 README.md                          │ ← 提交信息
  │                                         │
  │ 具体描述（可选）                          │
  └────────────────────────────────────────┘
  🔵 Commit directly to the `main` branch
  [Commit changes] 绿色按钮
```

5. 点 **Commit changes**

回到仓库首页，你的 README 已经渲染成漂亮的格式了！

---

## 🎯 仓库命名的好习惯

| ✅ 好的命名 | ❌ 不好的命名 | 为什么不好 |
|------------|-------------|-----------|
| `my-first-repo` | `仓库1` | 中文，终端里不方便 |
| `learn-github` | `learnGithub` | 大写，不同系统可能出问题 |
| `python-tutorial` | `xue_python_de_jiao_cheng` | 太长 |
| `awesome-project` | `test123` | 没有意义 |

**规则：** 小写英文 + 短横线连接 + 有意义。

---

## 🎯 接下来干什么

现在你有一个空仓库了。接下来把仓库下载到本地，在 VS Code 里编辑，再上传回来。

---

> **👉 下一步：[克隆、提交、推送 — 本地和 GitHub 同步 →](./clone-commit-push.md)**
