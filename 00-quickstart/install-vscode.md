# ⚡ 安装 VS Code

VS Code（全称 Visual Studio Code）是微软出品的一款**免费代码编辑器**。它轻量、速度快、扩展超多，是目前全球最流行的写代码工具。

---

## 📥 下载地址

**官网：** [https://code.visualstudio.com/](https://code.visualstudio.com/)

打开官网会自动识别你的操作系统，直接点那个大大的蓝色下载按钮就行。

---

## 🪟 Windows 安装

1. 打开 [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. 点击 **Download for Windows**（蓝色大按钮）
3. 下载完成后，双击 `VSCodeSetup-x64-xxx.exe`
4. 安装时**建议勾选下面两个选项**（非常重要！）：

   | 选项 | 作用 |
   |------|------|
   | ✅ 将 "通过 Code 打开" 添加到目录右键菜单 | 右键文件夹 → "通过 Code 打开" |
   | ✅ 将 "通过 Code 打开" 添加到文件右键菜单 | 右键文件 → "通过 Code 打开" |
   | ✅ 添加到 PATH | 终端里输入 `code` 就能打开 VS Code |

   > 其他选项默认就行，一路下一步直到完成。

5. 安装完成后打开 VS Code，你应该看到这样的界面：
   - 左侧竖条：**活动栏**（Activity Bar）
   - 中间大块：**编辑区**（Editor）
   - 底部横条：**状态栏**（Status Bar）

---

## 🍎 macOS 安装

1. 打开 [https://code.visualstudio.com/](https://code.visualstudio.com/)
2. 点击 **Download Mac Universal**（蓝色大按钮）
3. 下载完成后是一个 `.zip` 文件，双击解压得到 `Visual Studio Code.app`
4. 把 `Visual Studio Code.app` **拖进「应用程序」文件夹**
5. 双击打开

   > 💡 **小技巧**：想在终端里输入 `code .` 打开 VS Code 吗？
   >
   > 打开 VS Code → 按 `Cmd+Shift+P` → 输入 `shell command` → 选 `Shell Command: Install 'code' command in PATH` → 回车。

---

## 🐧 Linux 安装

### Ubuntu / Debian（推荐用 Snap）

```bash
sudo snap install code --classic
```

### 或者用 apt（官方源）

```bash
# 先装依赖
sudo apt update
sudo apt install wget gpg

# 添加微软的 GPG key 和源
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg /etc/apt/keyrings/packages.microsoft.gpg
sudo sh -c 'echo "deb [arch=amd64 signed-by=/etc/apt/keyrings/packages.microsoft.gpg] https://packages.microsoft.com/repos/code stable main" > /etc/apt/sources.list.d/vscode.list'

# 安装
sudo apt update
sudo apt install code
```

### Fedora / RHEL

```bash
sudo rpm --import https://packages.microsoft.com/keys/microsoft.asc
sudo sh -c 'echo -e "[code]\nname=Visual Studio Code\nbaseurl=https://packages.microsoft.com/yumrepos/vscode\nenabled=1\ngpgcheck=1\ngpgkey=https://packages.microsoft.com/keys/microsoft.asc" > /etc/yum.repos.d/vscode.repo'
sudo dnf install code
```

---

## ✅ 验证安装

打开终端（Windows 按 `Win+R` 输入 `cmd`，Mac 打开「终端」，Linux 直接开终端），输入：

```bash
code --version
```

如果输出类似 `1.xx.x` 的版本号，恭喜你装好了！

---

## 🎯 安装后第一件事

打开 VS Code，你会看到一个欢迎页。别急，先把扩展装了，这样你就能在这个仓库里舒服地看 `.md` 文件了。

---

> **👉 下一步：[安装 VS Code 必装扩展 →](./vscode-extensions.md)**
