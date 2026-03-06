# Nix 包管理器安装

Nix 是一个强大的纯函数式包管理器，提供可复现、声明式的环境管理。使用 Nix 安装 OpenClaw 可以确保环境完全一致，特别适合团队协作和 CI/CD 场景。

## 为什么选择 Nix

- **可复现性**: 相同的配置在任何机器上产生相同的环境
- **原子更新**: 升级和回滚都是原子操作
- **多版本共存**: 不同项目可以使用不同版本的依赖
- **纯净环境**: 不污染系统，依赖隔离
- **跨平台**: 支持 Linux 和 macOS

## 安装 Nix

### 单用户安装（推荐桌面环境）

```bash
curl -L https://nixos.org/nix/install | sh
```

### 多用户安装（推荐服务器环境）

```bash
curl -L https://nixos.org/nix/install | sh -s -- --daemon
```

### 启用 Flakes（推荐）

编辑 `~/.config/nix/nix.conf`：

```bash
mkdir -p ~/.config/nix
cat > ~/.config/nix/nix.conf << 'EOF'
experimental-features = nix-command flakes
EOF
```

重新加载配置：

```bash
. ~/.nix-profile/etc/profile.d/nix.sh
```

## 使用 Nix Shell

### 临时环境

```bash
# 进入包含所有依赖的 shell
nix-shell -p nodejs_20 git

# 退出 shell
exit
```

### 项目专用环境

创建 `shell.nix`：

```nix
{ pkgs ? import <nixpkgs> {} }:

pkgs.mkShell {
  buildInputs = with pkgs; [
    nodejs_20
    git
    yarn
  ];

  shellHook = ''
    echo "OpenClaw 开发环境已加载"
    echo "Node.js 版本: $(node --version)"
  '';
}
```

使用：

```bash
# 进入项目目录
cd ~/openclaw

# 加载环境
nix-shell

# 现在可以使用所有工具
npm install
npm run dev
```

## 使用 Flakes（现代方式）

创建 `flake.nix`：

```nix
{
  description = "OpenClaw 开发环境";

  inputs = {
    nixpkgs.url = "github:nixos/nixpkgs/nixos-unstable";
    flake-utils.url = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};
      in
      {
        devShells.default = pkgs.mkShell {
          buildInputs = with pkgs; [
            nodejs_20
            yarn
            git
            docker
            docker-compose
          ];

          shellHook = ''
            echo "OpenClaw 开发环境"
            echo "Node.js: $(node --version)"
            export PATH="$(pwd)/node_modules/.bin:$PATH"
          '';
        };

        packages.default = pkgs.stdenv.mkDerivation {
          pname = "openclaw";
          version = "1.0.0";
          src = ./.;
          
          buildInputs = with pkgs; [ nodejs_20 ];
          
          buildPhase = ''
            npm ci
            npm run build
          '';
          
          installPhase = ''
            mkdir -p $out
            cp -r dist $out/
            cp -r node_modules $out/
          '';
        };
      });
}
```

使用 Flakes：

```bash
# 进入开发 shell
nix develop

# 一次性运行命令
nix develop -c npm run build

# 构建包
nix build

# 运行应用
nix run
```

## NixOS 模块

对于 NixOS 用户，创建系统级配置：

```nix
# /etc/nixos/openclaw.nix
{ config, pkgs, ... }:

{
  services.openclaw = {
    enable = true;
    package = pkgs.openclaw;
    
    settings = {
      port = 3000;
      host = "0.0.0.0";
      database = {
        type = "postgresql";
        host = "localhost";
        port = 5432;
        name = "openclaw";
      };
    };
    
    environment = {
      NODE_ENV = "production";
      LOG_LEVEL = "info";
    };
  };

  # 自动启动
  systemd.services.openclaw = {
    description = "OpenClaw Server";
    after = [ "network.target" "postgresql.service" ];
    wantedBy = [ "multi-user.target" ];
    
    serviceConfig = {
      Type = "simple";
      User = "openclaw";
      Group = "openclaw";
      WorkingDirectory = "/var/lib/openclaw";
      ExecStart = "${pkgs.nodejs_20}/bin/node /var/lib/openclaw/dist/index.js";
      Restart = "always";
      RestartSec = 5;
      
      # 安全设置
      NoNewPrivileges = true;
      PrivateTmp = true;
      ProtectSystem = "strict";
      ProtectHome = true;
    };
  };

  # 创建用户
  users.users.openclaw = {
    isSystemUser = true;
    group = "openclaw";
    home = "/var/lib/openclaw";
    createHome = true;
  };
  
  users.groups.openclaw = {};
}
```

在 `/etc/nixos/configuration.nix` 中导入：

```nix
{
  imports = [
    ./openclaw.nix
  ];
}
```

应用配置：

```bash
sudo nixos-rebuild switch
```

## 常用命令

```bash
# 搜索包
nix search nixpkgs nodejs

# 安装包到用户环境
nix-env -iA nixpkgs.nodejs_20

# 卸载包
nix-env -e nodejs

# 列出已安装包
nix-env -q

# 更新所有包
nix-env -u

# 垃圾回收
nix-collect-garbage -d

# 查看存储使用
nix du

# 优化存储
nix store optimise
```

## Home Manager 集成

使用 Home Manager 管理用户配置：

```nix
# ~/.config/home-manager/home.nix
{ config, pkgs, ... }:

{
  home.packages = with pkgs; [
    nodejs_20
    yarn
    git
  ];

  # 环境变量
  home.sessionVariables = {
    NODE_ENV = "development";
  };

  # 自定义脚本
  home.file.".local/bin/openclaw-dev".text = ''
    #!/usr/bin/env bash
    cd ~/Projects/openclaw
    nix-shell --run "npm run dev"
  '';
  home.file.".local/bin/openclaw-dev".executable = true;
}
```

应用配置：

```bash
home-manager switch
```

## 故障排除

### SSL 证书问题

```bash
# 更新证书
nix-shell -p cacert --run ""
export SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt
```

### 存储空间不足

```bash
# 清理旧版本
nix-collect-garbage -d --max-freed 1G

# 查看存储使用详情
nix path-info -Sh /nix/store/* | sort -k2 -h
```

### 构建失败

```bash
# 强制重新构建
nix build --rebuild

# 查看详细日志
nix log /nix/store/...-openclaw
```
