# 🧩 Skills 储存点 — Obsidian + Reasonix 联动

> 把 Reasonix 的 Skills（技能/提示词模板）存在 Obsidian 里，用双向链接组织，形成你的 AI 工具库。

---

## 🎯 什么是 Skills

在 Reasonix 里，**Skills 就是预定义的提示词模板**，像一个 `.md` 文件，用 `[[斜杠命令]]` 调用。

你在 Reasonix 里告诉 AI 去执行某个 Skill，AI 按照 Skill 里的指令工作。

---

## 📂 Reasonix Skills 存在哪

### 用户级 Skills（全局）

```
~/.reasonix/commands/
```

### 项目级 Skills（只对当前项目有效）

```
项目目录/.reasonix/commands/
```

每个 `.md` 文件就是一个 Skill，文件名 = Skill 名。

---

## 🔄 用 Obsidian 管理 Skills 的工作流

### 方案一：Obsidian 仓库 = Skills 文件夹

把 Obsidian 的仓库直接建在 `~/.reasonix/commands/` （或软链接过来），这样：

- Obsidian 里写 Skills → 自动生效
- 双向链接连接相关 Skills
- 图谱视图看所有 Skills 的关系

**具体操作：**

```bash
# macOS / Linux
mkdir -p ~/.reasonix/commands
# 然后在 Obsidian 里「打开仓库」→ 选 ~/.reasonix/commands 这个文件夹

# Windows
mkdir %AppData%\reasonix\commands
# Obsidian 打开仓库 → 选 %AppData%\reasonix\commands
```

### 方案二：Obsidian 里建一个 Skills 文件夹

在你的 Obsidian 知识库里建一个 `Skills/` 文件夹，写完 Skill 后复制到 Reasonix 的 commands 目录。

这个方案的好处是：Skills 和其他笔记在一起，可以用 `[[链接]]` 连接。

### 方案三：用社区插件同步（推荐）

有一些社区工具可以自动同步 Obsidian 和 Reasonix：

- **reasonix-skill-powers**：[https://github.com/liu5540/reasonix-skill-powers](https://github.com/liu5540/reasonix-skill-powers)
- **superpowers-reasonix**：[https://github.com/christopherarter/superpowers-reasonix](https://github.com/christopherarter/superpowers-reasonix)

---

## ✍️ 写一个 Skill

Skill 就是一个 Markdown 文件，内容是给 AI 的指令。

**示例：`~/.reasonix/commands/review-code.md`**

```markdown
# 代码审查 Skill

请审查当前修改的代码：

## 检查清单
- [ ] 是否有明显的 Bug
- [ ] 命名是否清晰
- [ ] 是否有重复代码
- [ ] 错误处理是否完善
- [ ] 是否有安全隐患（注入、泄露等）

## 输出格式
- 用表格列出发现的问题
- 每个问题标明严重程度：🔴 严重 / 🟡 中等 / 🟢 建议
- 每个问题给出修改建议
```

在 Reasonix 里输入 `/review-code` 就可以调用。

---

## 📋 常用 Skills 模板

### Skill 模板 1：Git 提交信息生成

```markdown
# 生成 Git 提交信息

查看当前的 `git diff`，生成一条规范的提交信息。

格式：`类型: 简短描述`

类型可选：
- feat: 新功能
- fix: 修复 Bug
- docs: 文档修改
- style: 格式调整
- refactor: 重构
- test: 测试
- chore: 其他杂项
```

### Skill 模板 2：Markdown 教程大纲生成器

```markdown
# 生成教程大纲

为以下主题生成一个教程大纲：
$TOPIC

要求：
- 适合纯新手
- 每个章节一个 Markdown 文件
- 每章结尾有「下一步」链接
- 包含实操练习
```

### Skill 模板 3：API 调用示例生成

```markdown
# 生成 $LANG 语言的 $API API 调用示例

请生成一个完整的代码示例，包含：
1. 必要的依赖安装
2. 完整的请求代码
3. 错误处理
4. 响应解析
```

---

## 🗺️ 用 Obsidian 组织 Skills 的最佳实践

### 1. 给 Skills 加元数据（Frontmatter）

在 Skill 文件开头加 YAML 元数据：

```markdown
---
type: skill
category: git
tags: [git, commit, workflow]
created: 2026-06-30
---

# 生成 Git 提交信息
...
```

这样 Dataview 可以按类型、分类、标签来筛选 Skills。

### 2. 用 Dataview 列出所有 Skills

在 Obsidian 里建一个「Skills 索引」笔记：

```markdown
# 🧩 Skills 索引

## 代码相关
\`\`\`dataview
LIST
FROM "Skills"
WHERE contains(tags, "code")
SORT file.name ASC
\`\`\`

## Git 相关
\`\`\`dataview
LIST
FROM "Skills"
WHERE contains(tags, "git")
SORT file.name ASC
\`\`\`
```

### 3. 用双链连接相关 Skills

```markdown
# 代码审查 Skill

这个 Skill 和 [[生成 Git 提交信息]] 配合使用：
先审查代码，审查通过后生成规范的提交信息。

审查时请参考 [[安全审查 Skill]] 的安全检查项。
```

### 4. 用 MOC 管理 Skills 分类

```markdown
# 🧩 Skills MOC

## 📝 写作类
- [[生成教程大纲]]
- [[Markdown 格式检查]]

## 🔧 代码类
- [[代码审查 Skill]]
- [[生成单元测试]]
- [[重构建议]]

## 🔒 安全类
- [[安全审查 Skill]]
- [[依赖漏洞检查]]

## 📦 Git 类
- [[生成 Git 提交信息]]
- [[生成 PR 描述]]
```

---

## 🔄 完整工作流示例

假设你要给 `start_of_github` 仓库写一篇新教程：

```
① 在 Obsidian 里记录想法
   → 收件箱/新的教程想法.md

② 打开 Reasonix，加载项目
   → cd start_of_github && reasonix

③ 调用写作 Skill
   → /生成教程大纲 $TOPIC="Obsidian 知识库搭建"

④ AI 生成大纲后，你审核调整
   → 把大纲复制到 Obsidian 里作为笔记草稿

⑤ 逐章写内容
   → 每次用 Reasonix 的 /write-section Skill 辅助

⑥ 写完后用审查 Skill
   → /review-code（审查整个教程）

⑦ 提交到 GitHub
   → /生成 Git 提交信息
   → git commit + push
```

---

## 🎯 总结：三个工具的三角关系

```
         Obsidian
        （知识库 +
         Skills 仓库）
          /        \
         /          \
        /            \
   VS Code          Reasonix
 （编辑器 +        （AI 编程 Agent）
  Git GUI）
        \            /
         \          /
          \        /
           GitHub
         （代码托管 +
          协作平台）
```

- **VS Code**：写代码、写文档、操作 Git
- **GitHub**：存代码、协作、部署网站
- **Reasonix**：AI 辅助编程、执行任务
- **Obsidian**：记笔记、管理知识、储存 Skills

> 💡 你甚至可以把 Obsidian 的仓库文件夹设为本教程的目录，一边学一边记笔记，笔记之间双向链接，形成你的专属知识网络。

---

> **🏁 本教程到此结束！回到 [首页](../README.md) 看看还有什么遗漏的。**

> 📌 你已经学会了：
> ✅ 安装 VS Code + Git + Obsidian
> ✅ VS Code 的界面、编辑、终端、Git 操作
> ✅ GitHub 从创建仓库到 PR 到 Pages 部署
> ✅ OpenCode 和 Reasonix 的安装使用
> ✅ DeepSeek API 的注册和配置
> ✅ 用 Obsidian 搭建个人知识库 + Skills 储存点
