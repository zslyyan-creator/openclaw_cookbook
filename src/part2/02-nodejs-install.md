# Node.js 安装方式

Node.js 是运行 OpenClaw 的核心依赖。本章介绍多种安装 Node.js 的方法，你可以根据自己的环境选择最合适的方式。

## 方法一：官方安装包（推荐新手）

### macOS / Windows

1. 访问 [Node.js 官网](https://nodejs.org/)
2. 下载 LTS（长期支持）版本
3. 运行安装程序，按提示完成安装
4. 验证安装：

```bash
node --version
npm --version
```

### Linux

```bash
# 下载并解压
wget https://nodejs.org/dist/v20.11.0/node-v20.11.0-linux-x64.tar.xz
tar -xJf node-v20.11.0-linux-x64.tar.xz

# 移动到系统目录
sudo mv node-v20.11.0-linux-x64 /usr/local/node

# 添加环境变量
echo 'export PATH=/usr/local/node/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

## 方法二：包管理器安装

### Ubuntu / Debian

```bash
# 添加 NodeSource 仓库
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

# 安装 Node.js
sudo apt-get install -y nodejs

# 验证
node --version
```

### CentOS / RHEL / Fedora

```bash
# 添加 NodeSource 仓库
curl -fsSL https://rpm.nodesource.com/setup_20.x | sudo bash -

# 安装 Node.js
sudo yum install -y nodejs
# 或 Fedora
sudo dnf install -y nodejs
```

### Arch Linux

```bash
sudo pacman -S nodejs npm
```

### macOS (Homebrew)

```bash
# 安装 Homebrew（如未安装）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 安装 Node.js
brew install node@20

# 链接到 PATH
echo 'export PATH="/opt/homebrew/opt/node@20/bin:$PATH"' >> ~/.zshrc
```

## 方法三：版本管理器安装（推荐开发者）

使用版本管理器可以轻松切换 Node.js 版本，特别适合需要维护多个项目的开发者。

### 使用 nvm (Node Version Manager)

```bash
# 安装 nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# 加载 nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# 安装 Node.js LTS 版本
nvm install --lts

# 设置默认版本
nvm use --lts
nvm alias default lts/*

# 验证
nvm current
node --version
```

常用 nvm 命令：

```bash
# 列出可用版本
nvm ls-remote

# 安装特定版本
nvm install 20.11.0

# 切换版本
nvm use 20.11.0

# 列出本地已安装版本
nvm ls
```

### 使用 fnm (Fast Node Manager)

fnm 是用 Rust 编写的，速度更快，支持自动切换版本。

```bash
# macOS / Linux
brew install fnm

# 或使用安装脚本
curl -fsSL https://fnm.vercel.app/install | bash

# 初始化 fnm
eval "$(fnm env)"

# 安装 Node.js
fnm install --lts
fnm use --lts
fnm default lts/*
```

## 安装 OpenClaw

Node.js 安装完成后，即可安装 OpenClaw：

```bash
# 克隆仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

## 常见问题

### 权限错误

遇到 `EACCES` 权限错误时：

```bash
# 更改 npm 默认目录
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### 版本不兼容

```bash
# 检查 Node.js 版本
node --version

# 如果版本过低，使用 nvm 升级
nvm install 20
nvm use 20
```

### 网络超时

```bash
# 使用淘宝 npm 镜像（国内用户）
npm config set registry https://registry.npmmirror.com

# 或使用官方镜像
npm config set registry https://registry.npmjs.org/
```

### 内存不足

```bash
# 增加 Node.js 内存限制
export NODE_OPTIONS="--max-old-space-size=4096"

# 或者在安装时指定
NODE_OPTIONS="--max-old-space-size=4096" npm install
```

## 验证安装

完成安装后，运行以下命令验证 OpenClaw 是否正常工作：

```bash
# 检查版本
npm run version

# 运行测试
npm test

# 构建项目
npm run build
```

如果所有命令都成功执行，说明安装完成，可以开始使用 OpenClaw 了。
