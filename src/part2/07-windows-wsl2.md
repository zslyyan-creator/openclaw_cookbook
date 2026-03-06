# Windows WSL2 安装

对于 Windows 用户，我们强烈推荐使用 **WSL2 (Windows Subsystem for Linux)** 来运行 OpenClaw。WSL2 提供了一个完整的 Linux 内核，能够完美运行 OpenClaw 的所有功能，包括 Playwright 浏览器自动化。

## 1. 启用 WSL2

如果您尚未启用 WSL2，请按照以下步骤操作：

1. 以管理员身份打开 PowerShell。
2. 运行以下命令：
   ```powershell
   wsl --install
   ```
3. 重启计算机。
4. 安装完成后，默认会安装 Ubuntu。设置您的用户名和密码。

## 2. 更新 WSL2 系统

在 WSL2 终端中运行：
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential
```

## 3. 安装 Node.js (在 WSL2 中)

不要在 Windows 原生环境中安装 Node.js，请在 WSL2 内部安装。

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 20
nvm use 20
```

## 4. 安装 OpenClaw

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
npm install
```

## 5. 配置 Playwright (关键步骤)

在 WSL2 中运行 Playwright 需要安装特定的 Linux 依赖。

```bash
npx playwright install --with-deps
```

> **提示**：WSL2 现在支持运行 GUI 应用程序。如果您想在 WSL2 中看到浏览器窗口，请确保您的 Windows 版本支持 WSLg（Windows 10 21H2+ 或 Windows 11）。

## 6. 访问 OpenClaw

OpenClaw 默认运行在 `localhost:3000`。WSL2 会自动将端口转发到 Windows 主机，因此您可以直接在 Windows 浏览器中访问 `http://localhost:3000`。

## 7. 常见问题与排障

### 性能问题
WSL2 在访问 Windows 文件系统（如 `/mnt/c/`）时性能较慢。请务必将 OpenClaw 项目放在 WSL2 的原生文件系统中（如 `/home/your-user/openclaw`）。

### 内存限制
WSL2 默认可能会占用大量内存。您可以通过在 Windows 用户目录下创建 `.wslconfig` 文件来限制内存使用：
```ini
[wsl2]
memory=4GB
processors=2
```

### 网络连接
如果 WSL2 无法访问互联网，请尝试重启 WSL：
```powershell
wsl --shutdown
```

下一章我们将介绍如何在云服务器（VPS）上进行部署。
