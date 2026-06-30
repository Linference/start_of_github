# 📋 用 Issues 管理任务

> Issue 不是只能提 Bug。把它当**任务清单**、**讨论板**、**进度跟踪器**用，比很多专门的项目管理软件还顺手。

---

## 🎯 Issue 是什么

一个 Issue 就是一张**任务卡片**，包含：

- **标题**：一句话说清楚要做什么
- **正文**：Markdown 格式，详细描述
- **标签**：`bug` `documentation` `enhancement` 等分类
- **负责人**：谁来做
- **评论**：所有人都可以讨论
- **状态**：Open（进行中）/ Closed（已完成）

---

## ✍️ 创建 Issue

1. 仓库首页 → `📋 Issues` 标签
2. 点绿色的 **[New issue]** 按钮
3. 写标题和正文，格式用 Markdown
4. 选标签、分配负责人
5. 点 **[Submit new issue]**

---

## 📝 Issue 怎么写（模板参考）

### Bug 报告模板

```markdown
## 🐛 Bug 描述
点击登录按钮没有反应

## 🔄 复现步骤
1. 打开登录页面
2. 输入用户名和密码
3. 点击「登录」按钮
4. 页面没有任何反应

## ✅ 期望行为
点击后应该跳转到首页

## 🖥️ 环境
- 操作系统：Windows 11
- 浏览器：Chrome 120

## 📸 截图
（如果有截图粘贴到这里）
```

### 功能请求模板

```markdown
## 💡 功能描述
希望能在教程仓库里加入 Obsidian 的使用教程

## 🤔 为什么要加
很多新手不知道怎么记笔记，Obsidian 是个好工具

## 📝 建议包含什么
- Obsidian 安装
- 基本操作
- 和 Reasonix 联动的例子
```

### 任务模板

```markdown
## 📝 任务
编写 VS Code 界面解剖教程

## ✅ 验收条件
- [ ] 标注每个区域叫什么
- [ ] 配有 ASCII 示意图
- [ ] 列出主要快捷键
- [ ] 有「下一步」链接
```

---

## 🏷️ 用标签（Labels）分类

GitHub 自带一些标签，也可以自定义：

| 标签 | 颜色 | 用途 |
|------|------|------|
| `bug` | 🔴 红色 | 出了问题 |
| `documentation` | 🔵 蓝色 | 文档相关 |
| `enhancement` | 🟢 青色 | 功能改进 |
| `good first issue` | 🟢 绿色 | 适合新手的任务 |
| `help wanted` | 🟡 黄色 | 需要帮助 |
| `question` | 🔴 红色 | 提问讨论 |

---

## 📎 Issue 里可以玩的花样

### @ 提及

```
@zhangsan 你看看这个问题
```

被 @ 的人会收到通知。

### # 引用

```
这个 Bug 是在 PR #5 里引入的
```

`#5` 自动变成可点击的链接，指向第 5 号 Issue 或 PR。

### 任务列表（Checklist）

```markdown
- [x] 安装 VS Code
- [x] 安装 Git
- [ ] 创建第一个仓库
- [ ] 学分支和 PR
```

GitHub 会渲染成可勾选的复选框。

### 在 Commit 里关闭 Issue

在提交信息里写：

```
修复登录页面 Bug，fixes #3
```

或者：

```
Closes #3
Resolves #3
```

这个 Commit 合并到 main 后，#3 Issue 自动关闭。

---

## 📊 Issue 不是只能你一个人用

可以：
- 让其他人提 Bug
- 让别人提功能建议
- 公开讨论设计方案
- 作为 FAQ（常见问题）收集

---

## 🎯 本教程仓库的 Issue 用法示例

在本教程仓库里，你可以这样用 Issues：

```
Issues 列表:

  □ → 添加 OpenCode 详细教程        #1   enhancement
  □ → README 里的链接失效了          #2   bug
  □ → 能不能加个视频教程？           #3   question
  □ → 翻译成英文版                   #4   help wanted
```

每个 Issue 下面可以讨论、分配任务、最终变成 PR。

---

> **👉 下一步：[用 GitHub Pages 免费部署网站 →](./06-GitHub-Pages部署.md)**
