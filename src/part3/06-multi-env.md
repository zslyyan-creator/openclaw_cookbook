# 多环境配置管理：切换不同的"工作模式"

> **本章故事**：想象你是一位身兼数职的专业人士：白天是严谨的软件工程师，晚上是自由创作者，周末还是开源社区贡献者。每种身份都需要不同的工具、环境和工作方式。OpenClaw 的多环境配置让你能够像切换"工作模式"一样，在不同场景间无缝转换。

## 开篇故事：身份错位的尴尬

周五晚上，小周在家赶一个开源项目的代码。他快速提交了一个重要修复：

```bash
$ git commit -m "Fix critical bug in auth module"
$ git push
```

第二天一早，他收到社区的评论：

```
@contributor: "感谢修复！不过为什么提交者显示 'zhou@company.com'？"
@zhou: "啊！我用了公司邮箱提交开源代码..."
```

更糟糕的是，公司的代码审计邮件也来了："检测到使用公司邮箱向外部仓库提交代码，请说明原因。"

小周哭笑不得。他需要一种方法，让 OpenClaw 在不同项目自动使用正确的身份。

---

## 配置分层模型：理解"优先级"

OpenClaw 采用分层配置系统，就像洋葱一样，从外到内层层覆盖：

```
┌─────────────────────────────────────────────────────────┐
│  第1层：命令行参数 (CLI Flags)                            │
│  威力：★★★★★ 最高                                        │
│  示例：--verbose, --config-path                          │
│  场景：临时调整单次运行                                    │
├─────────────────────────────────────────────────────────┤
│  第2层：环境变量 (Environment Variables)                  │
│  威力：★★★★☆ 很高                                        │
│  示例：OPENCLAW_IDENTITY_NAME                            │
│  场景：CI/CD 流水线、脚本自动化                            │
├─────────────────────────────────────────────────────────┤
│  第3层：项目级配置 (.openclaw.json)                       │
│  威力：★★★★☆ 很高                                        │
│  位置：当前工作目录                                       │
│  场景：团队规范、项目特殊需求                              │
├─────────────────────────────────────────────────────────┤
│  第4层：本地覆盖 (openclaw.local.json)                    │
│  威力：★★★☆☆ 中等                                        │
│  位置：~/.openclaw/                                       │
│  场景：机器特定的敏感信息                                  │
├─────────────────────────────────────────────────────────┤
│  第5层：全局配置 (openclaw.json)                          │
│  威力：★★★☆☆ 中等                                        │
│  位置：~/.openclaw/                                       │
│  场景：个人习惯、默认设置                                  │
├─────────────────────────────────────────────────────────┤
│  第6层：系统默认值 (Built-in)                             │
│  威力：★☆☆☆☆ 保底                                        │
│  场景：新用户初始值                                       │
└─────────────────────────────────────────────────────────┘
```

### 优先级速查表

| 优先级 | 来源 | 覆盖能力 | 适用场景 |
|-------|------|---------|---------|
| 1 | CLI Flags | 完全覆盖 | 临时调整 |
| 2 | 环境变量 | 覆盖特定字段 | 自动化脚本 |
| 3 | 项目配置 | 覆盖全局 | 团队协作 |
| 4 | 本地覆盖 | 覆盖敏感项 | 机器专属 |
| 5 | 全局配置 | 基础设置 | 个人偏好 |
| 6 | 系统默认 | 保底方案 | 初始状态 |

---

## Profile 系统：一键切换"人格"

Profile 是 OpenClaw 的多身份管理核心功能。

### 定义多个 Profile

```json
{
  "version": "1.0",
  "profiles": {
    "work": {
      "identity": {
        "name": "周明",
        "email": "zhouming@bigcorp.com",
        "username": "zhouming-bigcorp"
      },
      "workspace": {
        "default_path": "~/work-projects",
        "editor": "vscode",
        "hooks": {
          "pre_init": "check-vpn-connection"
        }
      },
      "cli": {
        "theme": "corporate-blue",
        "verbose": false
      }
    },
    "personal": {
      "identity": {
        "name": "Zhou Ming",
        "email": "zhou@opensource.dev",
        "username": "zhouming_dev"
      },
      "workspace": {
        "default_path": "~/personal-projects",
        "editor": "cursor",
        "hooks": {
          "post_init": "git remote add origin personal-repo"
        }
      },
      "cli": {
        "theme": "dracula",
        "verbose": true
      }
    },
    "freelance": {
      "identity": {
        "name": "M. Zhou",
        "email": "contact@mingzhou.dev",
        "username": "freelance-zhou"
      },
      "workspace": {
        "default_path": "~/clients",
        "editor": "vscode",
        "auto_open": true
      }
    }
  }
}
```

### Profile 切换命令

```bash
# 查看所有可用 Profile
$ openclaw config profiles list

可用 Profile:
  * work      ← 当前激活
    personal
    freelance

# 切换到个人模式
$ openclaw config use-profile personal
✓ 已切换到 'personal' Profile

# 查看当前 Profile 详情
$ openclaw config profiles show

当前 Profile: personal

身份:
  姓名: Zhou Ming
  邮箱: zhou@opensource.dev

工作空间:
  默认路径: ~/personal-projects
  编辑器: cursor

# 临时使用其他 Profile 运行命令
$ OPENCLAW_PROFILE=work openclaw init company-project
```

### Profile 自动切换

让项目自动选择正确的 Profile：

```json
// ~/work-projects/secret-project/.openclaw.json
{
  "profile": "work",
  "workspace": {
    "hooks": {
      "pre_init": "security-check"
    }
  }
}
```

```json
// ~/personal-projects/blog/.openclaw.json
{
  "profile": "personal"
}
```

进入目录时自动切换：

```bash
$ cd ~/work-projects/secret-project
🦞 检测到项目 Profile 'work'，已自动切换

$ cd ~/personal-projects/blog
🦞 检测到项目 Profile 'personal'，已自动切换
```

---

## 项目级配置：团队的"共同约定"

项目级 `.openclaw.json` 是团队协作的重要工具。

### 典型项目配置

```json
{
  "profile": "work",
  "workspace": {
    "editor": "vscode",
    "hooks": {
      "post_init": [
        "npm install",
        "npm run setup",
        "git init",
        "git remote add origin git@github.com:company/project.git"
      ],
      "pre_commit": "npm run lint && npm test"
    },
    "exclude": [
      "node_modules",
      ".next",
      "dist",
      "coverage"
    ]
  },
  "cli": {
    "verbose": true
  }
}
```

### 项目配置 vs 个人配置

| 配置项 | 放在项目级？ | 原因 |
|-------|------------|------|
| 编辑器选择 | ✓ | 团队统一工具 |
| 代码规范钩子 | ✓ | 保证代码质量 |
| Git 远程地址 | ✓ | 项目特定 |
| 个人姓名 | ✗ | 因人而异 |
| 个人邮箱 | ✗ | 公司 vs 个人 |
| API 密钥 | ✗ | 敏感信息 |

### 实战对话：团队配置统一

```
Tech Lead："我们需要统一团队的开发环境。"
🦞 龙虾："可以在项目根目录创建 .openclaw.json 文件。"

Tech Lead："应该包含什么？"
🦞 龙虾："建议包含："

{
  "workspace": {
    "editor": "vscode",
    "hooks": {
      "post_init": [
        "npm install",
        "npm run prepare"
      ],
      "pre_commit": "npm run lint:fix"
    },
    "exclude": [
      "node_modules",
      ".next",
      "dist"
    ]
  }
}

🦞 龙虾："这样每个团队成员进入项目时，都会使用统一的配置。"

Tech Lead："个人身份怎么办？"
🦞 龙虾："个人身份保留在各自的全局配置中，不会被覆盖。"
```

---

## 环境变量驱动的切换

环境变量是自动化场景下切换配置的最快方式。

### 常用环境变量

| 环境变量 | 作用 | 示例值 |
|---------|------|-------|
| `OPENCLAW_PROFILE` | 激活特定 Profile | `work`, `personal` |
| `OPENCLAW_CONFIG_PATH` | 使用自定义配置文件 | `/path/to/config.json` |
| `OPENCLAW_ENV` | 设置环境名称 | `dev`, `staging`, `prod` |
| `OPENCLAW_WORKSPACE_PATH` | 覆盖工作目录 | `/tmp/build` |

### CI/CD 场景示例

```yaml
# .github/workflows/deploy.yml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup OpenClaw
        run: |
          # 设置 CI 专用身份
          export OPENCLAW_IDENTITY_NAME="GitHub Actions"
          export OPENCLAW_IDENTITY_EMAIL="actions@github.com"
          
          # 禁用交互功能
          export OPENCLAW_CLI_VERBOSE="false"
          export OPENCLAW_WORKSPACE_AUTO_OPEN="false"
          
          # 验证配置
          openclaw config validate
      
      - name: Deploy
        run: openclaw deploy --env=production
```

### 脚本场景示例

```bash
#!/bin/bash
# switch-mode.sh - 快速切换工作模式

MODE=$1

case $MODE in
  work)
    export OPENCLAW_PROFILE="work"
    export PS1="[💼] $PS1"
    cd ~/work-projects
    echo "🦞 已切换到工作模式"
    ;;
  personal)
    export OPENCLAW_PROFILE="personal"
    export PS1="[🏠] $PS1"
    cd ~/personal-projects
    echo "🦞 已切换到个人模式"
    ;;
  freelance)
    export OPENCLAW_PROFILE="freelance"
    export PS1="[💰] $PS1"
    cd ~/clients
    echo "🦞 已切换到外包模式"
    ;;
  *)
    echo "用法: $0 {work|personal|freelance}"
    exit 1
    ;;
esac

# 显示当前配置
openclaw config profiles show
```

---

## 本地覆盖文件：机器专属的秘密

`openclaw.local.json` 用于存放不应同步的本地配置。

### 使用场景

| 场景 | 示例 |
|-----|------|
| 机器特定路径 | `/Users/macbook/...` vs `/home/desktop/...` |
| API 密钥 | `api_key: "sk-..."` |
| 个人令牌 | `github_token: "ghp_..."` |
| 本地开发服务器端口 | `port: 3001` (避免冲突) |

### 配置示例

```json
// ~/.openclaw/openclaw.local.json
{
  "identity": {
    "api_key": "sk-xxxxxxxxxxxxxxxx",
    "github_token": "ghp_xxxxxxxxxxxxxxxx"
  },
  "workspace": {
    "backup_path": "/Volumes/ExternalDrive/backups"
  },
  "cli": {
    "history_file": "~/.openclaw/.private_history"
  }
}
```

### Git 忽略设置

```bash
# ~/.gitignore
# 确保 local.json 不会被同步到 Git
*.local.json
.openclaw.local.json

# 或者更精确
~/.openclaw/openclaw.local.json
```

---

## 最佳实践总结

### 配置组织建议

```
~/.openclaw/
├── openclaw.json              # 全局配置（可同步）
├── openclaw.local.json        # 本地配置（不同步）
├── profiles/
│   ├── work.json             # 公司 Profile
│   ├── personal.json         # 个人 Profile
│   └── freelance.json        # 外包 Profile
└── backups/                  # 配置备份
```

### 黄金法则

1. **敏感信息放 local.json**：API 密钥、令牌等
2. **团队规范放项目级**：编辑器、钩子、排除规则
3. **个人习惯放全局**：主题、默认路径、姓名
4. **临时调整用环境变量**：CI/CD、脚本中
5. **复杂场景用 Profile**：多身份、多工作模式

### 检查清单

- [ ] 全局配置包含通用设置，无敏感信息
- [ ] 项目配置包含团队规范
- [ ] local.json 已加入 .gitignore
- [ ] Profile 覆盖了所有工作场景
- [ ] CI/CD 使用环境变量覆盖个人设置
- [ ] 定期运行 `openclaw config validate` 检查健康

---

## 故障排查：多环境常见问题

### 问题一：Profile 切换后配置未生效

**症状**：
```bash
$ openclaw config use-profile work
✓ 已切换到 'work' Profile

$ openclaw config get identity.email
personal@example.com  # 仍然是个人邮箱！
```

**诊断**：
```bash
$ openclaw config debug identity.email

Layer 5 (全局): work@company.com
Layer 2 (env OPENCLAW_IDENTITY_EMAIL): personal@example.com ← 生效中
```

**原因**：环境变量优先级高于 Profile。

**解决**：
```bash
unset OPENCLAW_IDENTITY_EMAIL
openclaw config use-profile work
```

### 问题二：项目配置覆盖了不该覆盖的设置

**症状**：进入项目后，个人身份变成了公司身份。

**诊断**：
```bash
$ cat .openclaw.json
{
  "identity": {
    "email": "work@company.com"  # 项目级不应该设置这个！
  }
}
```

**解决**：将个人身份相关配置从项目级移除，只保留团队规范。

---

## 小结

多环境配置管理是 OpenClaw 的高级功能，让你能够：

1. **分层配置**：理解优先级，合理使用覆盖机制
2. **Profile 切换**：一键变换工作身份
3. **项目级规范**：团队协作保持一致
4. **环境变量**：自动化场景灵活配置
5. **本地隔离**：敏感信息安全存放

就像一位演员在不同剧目中扮演不同角色一样，配置好多环境的 OpenClaw 能够在各种场景下都表现得恰到好处。
