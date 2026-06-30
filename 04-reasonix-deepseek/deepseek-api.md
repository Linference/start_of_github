# 🔑 注册 DeepSeek API

> DeepSeek 是国内 AI 公司深度求索推出的 API 服务。Reasonix 默认用它作为 AI 引擎。

---

## 🔗 关键链接

| 内容 | 链接 |
|------|------|
| **DeepSeek 官网** | [https://www.deepseek.com](https://www.deepseek.com) |
| **API 开放平台（注册/获取 Key）** | [https://platform.deepseek.com](https://platform.deepseek.com) |
| **API 文档** | [https://platform.deepseek.com/api-docs](https://platform.deepseek.com/api-docs) |
| **价格页** | [https://platform.deepseek.com/pricing](https://platform.deepseek.com/pricing) |

---

## 📝 注册步骤

### 第一步：注册账号

1. 打开 [https://platform.deepseek.com](https://platform.deepseek.com)
2. 点右上角「注册」或「Sign up」
3. 可以用手机号或邮箱注册
4. 收到验证码后填入，设置密码
5. 注册完成，登录

### 第二步：进入 API Keys 页面

登录后，在左侧菜单找到 **「API Keys」**（或「API 密钥」）。

### 第三步：创建 API Key

1. 点 **「创建新的 API Key」**（或「Create new API key」）
2. 给 Key 取个名字，比如 `reasonix-local`
3. 点创建，系统会生成一个 `sk-` 开头的字符串

```
sk-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> ⚠️ **这个 Key 只显示一次！** 赶紧复制保存。如果丢了，只能删掉重新创建一个。

---

## 💰 费用说明

DeepSeek API 是**按量付费**的，用多少花多少：

| 模型 | 输入价格（每 100 万 Token） | 输出价格（每 100 万 Token） |
|------|---------------------------|----------------------------|
| deepseek-v4-flash | 极低 | 极低 |
| deepseek-v4 | 低 | 低 |

> 💡 新注册用户通常有**免费额度**（具体以平台当前活动为准）。个人日常使用，一个月几块钱到十几块钱就够了。

> 💡 Reasonix 的前缀缓存优化会让实际花费更低——很多 Token 被缓存后不重复计费。

---

## ⚙️ 把 API Key 配置到 Reasonix

### 方式一：环境变量（推荐）

**macOS / Linux：**

在终端里执行一次（或者写入 `~/.bashrc` / `~/.zshrc` 让它永久生效）：

```bash
export DEEPSEEK_API_KEY="sk-你的APIKey"
```

写入配置文件让它每次开机自动生效：

```bash
# 如果用 bash
echo 'export DEEPSEEK_API_KEY="sk-你的APIKey"' >> ~/.bashrc

# 如果用 zsh（macOS 默认）
echo 'export DEEPSEEK_API_KEY="sk-你的APIKey"' >> ~/.zshrc
```

**Windows（PowerShell）：**

```powershell
# 当前会话
$env:DEEPSEEK_API_KEY="sk-你的APIKey"

# 永久设置（管理员权限 PowerShell）
[System.Environment]::SetEnvironmentVariable('DEEPSEEK_API_KEY', 'sk-你的APIKey', 'User')
```

### 方式二：Reasonix 全局 .env 文件

Reasonix 1.8.1+ 支持全局 `.env` 文件：

- **macOS / Linux**：`~/.reasonix/.env`
- **Windows**：`%AppData%\reasonix\.env`

文件内容：

```
DEEPSEEK_API_KEY=sk-你的APIKey
```

### 方式三：`reasonix setup` 时让配置向导帮你存

运行 `reasonix setup`，按照提示输入 API Key，Reasonix 自动保存。

---

## ✅ 验证 API Key 是否有效

```bash
# 用 Reasonix 快速测试
reasonix run "hello, 用中文回复我：今天天气真好"

# 如果正常回复了，说明 API Key 配置成功 ✅
```

或者用 curl 直接测试：

```bash
curl https://api.deepseek.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-你的APIKey" \
  -d '{
    "model": "deepseek-v4-flash",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

如果返回正常的 JSON 响应，说明 Key 没问题。

---

## ❓ 常见问题

| 问题 | 解决 |
|------|------|
| **注册收不到验证码** | 检查短信拦截，或者换邮箱注册 |
| **API Key 丢了** | 去 platform.deepseek.com → API Keys → 删掉旧的 → 新建一个 |
| **提示 401 Unauthorized** | API Key 不对或过期，检查一下 |
| **提示 402 / 余额不足** | 去 platform.deepseek.com 充值 |
| **国内网络访问慢** | DeepSeek 是国内服务，国内网络应该很快 |
| **DeepSeek 和 OpenAI API 格式兼容吗** | ✅ 完全兼容，`base_url` 改成 `https://api.deepseek.com` 就行 |

---

## 🎯 配置回顾

装好 Reasonix + 拿到 API Key + 设置好环境变量后，你的 `reasonix.toml` 应该是这样的：

```toml
default_model = "deepseek-flash"

[[providers]]
name        = "deepseek-flash"
kind        = "openai"
base_url    = "https://api.deepseek.com"
model       = "deepseek-v4-flash"
api_key_env = "DEEPSEEK_API_KEY"
```

启动：

```bash
reasonix
# 或者
reasonix run "你的任务描述"
```

---

> **👉 下一步：[Obsidian 个人知识体系 →](../05-obsidian/obsidian-intro.md)**

> 📌 AI 工具链篇到此结束。现在你已经会装 OpenCode、Reasonix，也注册好了 DeepSeek API！
