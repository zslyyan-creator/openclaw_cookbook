# Linux 系统安装

Linux 是 OpenClaw 运行最理想的平台。本章将涵盖在主流 Linux 发行版（Ubuntu, Debian, CentOS, Arch Linux）上原生安装 OpenClaw 的步骤。

## 1. 系统更新与基础工具

在开始之前，请确保系统已更新并安装了必要的构建工具。

### Ubuntu / Debian
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential
```

### CentOS / RHEL / Fedora
```bash
sudo yum update -y
sudo yum groupinstall -y "Development Tools"
sudo yum install -y git curl
```

### Arch Linux
```bash
sudo pacman -Syu
sudo pacman -S git curl base-devel
```

## 2. 安装 Node.js

推荐使用 `nvm` 或 `fnm` 来管理 Node.js 版本，详见 [Node.js 安装方式](./02-nodejs-install.md)。

快速安装脚本（使用 nvm）：
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
nvm install 20
nvm use 20
```

## 3. 获取 OpenClaw 源码

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
npm install
```

## 4. 安装 Playwright 浏览器依赖

OpenClaw 依赖 Playwright 进行网页自动化。在 Linux 上，您需要安装一些系统库来运行浏览器。

```bash
# 安装 Playwright 及其依赖
npx playwright install --with-deps
```

> **注意**：如果您在无头（Headless）服务器上运行，Playwright 会自动处理必要的 X11 或 Wayland 依赖。

## 5. 配置 Systemd 服务 (推荐)

为了让 OpenClaw 在后台运行并在系统重启后自动启动，建议配置 Systemd。

1. 创建服务文件：
```bash
sudo nano /etc/systemd/system/openclaw.service
```

2. 粘贴以下内容（请根据实际路径修改 `User` 和 `ExecStart`）：
```ini
[Unit]
Description=OpenClaw Service
After=network.target

[Service]
Type=simple
User=your-username
WorkingDirectory=/home/your-username/openclaw
ExecStart=/home/your-username/.nvm/versions/node/v20.x.x/bin/node dist/index.js
Restart=on-failure
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
```

3. 启动并启用服务：
```bash
sudo systemctl daemon-reload
sudo systemctl start openclaw
sudo systemctl enable openclaw
```

## 6. 常见问题与排障

### 权限问题
如果遇到 `EACCES` 错误，请确保当前用户对项目目录有读写权限：
```bash
sudo chown -R $USER:$USER ~/openclaw
```

### 缺少共享库
运行 Playwright 时如果提示缺少 `.so` 文件，请再次运行：
```bash
npx playwright install-deps
```

### 内存溢出
在小内存 VPS 上，构建项目可能会失败。可以尝试增加 Swap 空间：
```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```

下一章我们将介绍如何在 Windows WSL2 环境下进行安装。
