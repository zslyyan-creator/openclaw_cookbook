# macOS 原生安装

macOS 是 OpenClaw 的主要开发平台之一，提供流畅的原生体验。本章介绍在 macOS 上安装 OpenClaw 的最佳实践。

## 系统要求

- macOS 10.15 (Catalina) 或更高版本
- Apple Silicon (M1/M2/M3) 或 Intel 处理器
- 至少 8GB RAM
- 10GB 可用磁盘空间

## 安装 Homebrew

Homebrew 是 macOS 上最流行的包管理器，推荐使用它来安装依赖：

```bash
# 安装 Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 添加到 PATH（Apple Silicon Mac）
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"

# 验证安装
brew --version
```

## 安装 Node.js

```bash
# 安装 Node.js LTS 版本
brew install node@20

# 链接到 PATH
echo 'export PATH="/opt/homebrew/opt/node@20/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc

# 验证
node --version
npm --version
```

## 安装 OpenClaw

### 方法一：使用 Homebrew

```bash
# 添加 OpenClaw tap
brew tap openclaw/tap

# 安装 OpenClaw
brew install openclaw

# 启动服务
brew services start openclaw
```

### 方法二：从源码安装

```bash
# 克隆仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 安装依赖
npm install

# 构建项目
npm run build

# 启动开发服务器
npm run dev
```

### 方法三：使用安装脚本

```bash
# 下载并运行安装脚本
curl -fsSL https://openclaw.dev/install.sh | bash

# 脚本会自动安装所有依赖并配置环境
```

## 配置开发环境

### 推荐工具

```bash
# 安装 Xcode Command Line Tools（如未安装）
xcode-select --install

# 安装 Git
brew install git

# 安装 Watchman（提升文件监听性能）
brew install watchman

# 安装 jq（JSON 处理工具）
brew install jq
```

### 配置 Git

```bash
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
git config --global init.defaultBranch main
```

### 配置 Shell（推荐）

```bash
# 安装 Oh My Zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"

# 安装常用插件
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting

# 编辑 ~/.zshrc 添加插件
# plugins=(git node npm zsh-autosuggestions zsh-syntax-highlighting)
```

## Apple Silicon 注意事项

在 M1/M2/M3 Mac 上，某些 npm 包可能需要 Rosetta 2：

```bash
# 安装 Rosetta 2（如未安装）
softwareupdate --install-rosetta --agree-to-license

# 使用 x86 架构运行 Node
arch -x86_64 zsh

# 或在安装时指定架构
arch -x86_64 npm install
```

## 常用命令

```bash
# 启动开发服务器
npm run dev

# 构建生产版本
npm run build

# 运行测试
npm test

# 代码检查
npm run lint

# 格式化代码
npm run format
```

## 使用 LaunchAgent 自动启动

创建自动启动配置：

```bash
# 创建 plist 文件
cat > ~/Library/LaunchAgents/com.openclaw.server.plist << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.openclaw.server</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/node</string>
        <string>/Users/YOUR_USERNAME/openclaw/dist/index.js</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/openclaw/logs/stdout.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/openclaw/logs/stderr.log</string>
    <key>WorkingDirectory</key>
    <string>/Users/YOUR_USERNAME/openclaw</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
        <key>NODE_ENV</key>
        <string>production</string>
    </dict>
</dict>
</plist>
EOF

# 加载配置
launchctl load ~/Library/LaunchAgents/com.openclaw.server.plist

# 启动服务
launchctl start com.openclaw.server

# 停止服务
launchctl stop com.openclaw.server

# 卸载配置
launchctl unload ~/Library/LaunchAgents/com.openclaw.server.plist
```

## 故障排除

### 权限问题

```bash
# 修复 npm 权限
sudo chown -R $(whoami) ~/.npm

# 或使用 nvm 管理 Node 版本
brew install nvm
```

### 端口被占用

```bash
# 查找占用 3000 端口的进程
lsof -i :3000

# 结束进程
kill -9 <PID>
```

### 构建失败

```bash
# 清理缓存
npm cache clean --force
rm -rf node_modules package-lock.json

# 重新安装
npm install
```

### 文件监听限制

```bash
# 增加文件描述符限制
echo 'ulimit -n 10240' >> ~/.zshrc

# 或使用 launchctl
launchctl limit maxfiles 65536 200000
```

## 卸载

```bash
# 如果使用 Homebrew 安装
brew services stop openclaw
brew uninstall openclaw
brew untap openclaw/tap

# 如果从源码安装
rm -rf ~/openclaw
rm ~/Library/LaunchAgents/com.openclaw.server.plist
```
