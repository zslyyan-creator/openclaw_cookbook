# 配置文件结构：龙虾的"身份证与户口本"

> **本章故事**：想象一下你领养了一只神奇的太空龙虾作为助手。为了让龙虾了解"我是谁、我在哪、我要怎么工作"，你需要给它准备一套完整的"身份证明系统"。这就是 OpenClaw 配置文件的作用。

## 开篇故事：小王的龙虾初体验

小王刚入职一家科技公司，听说 OpenClaw 可以大幅提升开发效率。他兴冲冲地安装了软件，却发现龙虾助手一脸茫然：

```
🦞 龙虾："你好...请问你是哪位？我们要在哪里工作？"
小王："我是小王啊，就在这里工作！"
🦞 龙虾："抱歉，我看不到你的身份信息。请帮我填写'户口本'好吗？"
```

原来，OpenClaw 需要一份详细的"自我介绍"才能提供个性化服务。这份介绍就是 `openclaw.json` 配置文件。

---

## 核心配置文件路径

OpenClaw 会在特定位置寻找它的"户口本"。就像每个人有自己的身份证存放位置一样：

| 操作系统 | 默认配置文件路径 | 说明 |
|---------|----------------|------|
| Linux | `~/.openclaw/openclaw.json` | 隐藏目录，符合 XDG 规范 |
| macOS | `~/.openclaw/openclaw.json` | 与 Linux 保持一致 |
| Windows | `%USERPROFILE%\.openclaw\openclaw.json` | 通常位于 `C:\Users\你的用户名` |

### 快速定位配置文件

```bash
# 查看当前使用的配置文件路径
openclaw config path

# 在终端中直接打开配置目录
# Linux/macOS
open ~/.openclaw

# Windows (PowerShell)
explorer $env:USERPROFILE\.openclaw
```

### 首次配置向导

如果你还没有配置文件，OpenClaw 会像贴心管家一样引导你完成设置：

```bash
$ openclaw onboard

🦞 欢迎来到 OpenClaw！我是你的太空龙虾助手。
   为了给你提供最佳体验，我需要了解一些事情...

? 你的名字: 小王
? 你的邮箱: wang@example.com
? 默认项目目录: ~/projects
? 首选编辑器: (使用方向键选择)
  ◉ VS Code
    Cursor
    Vim
    Emacs

✓ 配置文件已创建: ~/.openclaw/openclaw.json
```

---

## JSON 结构全景图

想象 `openclaw.json` 是一份详细的"员工档案表"，包含以下板块：

```json
{
  "version": "1.0",
  "identity": {
    "name": "你的姓名",
    "email": "your.email@example.com",
    "bio": "个人简介"
  },
  "workspace": {
    "default_path": "~/projects",
    "editor": "vscode",
    "hooks": {}
  },
  "cli": {
    "theme": "dark",
    "verbose": false
  },
  "profiles": {
    "work": { ... },
    "personal": { ... }
  },
  "environments": {
    "development": { ... },
    "production": { ... }
  }
}
```

### 结构对照表

| 顶级字段 | 作用 | 类比 |
|---------|------|------|
| `version` | 配置格式版本 | 档案表的版本号 |
| `identity` | 你是谁 | 身份证信息 |
| `workspace` | 在哪里工作 | 办公室地址和设施 |
| `cli` | 怎么交流 | 沟通偏好设置 |
| `profiles` | 不同身份 | 多重人格档案 |
| `environments` | 不同环境 | 不同工作地点 |

---

## 配置加载顺序：层层递进的"洋葱模型"

OpenClaw 采用"洋葱式"配置加载策略，从外到内层层覆盖：

```
┌─────────────────────────────────────────────────────┐
│  Layer 1: 系统默认值 (最底层)                        │
│  → 硬编码的保底设置                                  │
├─────────────────────────────────────────────────────┤
│  Layer 2: 全局配置文件                               │
│  → ~/.openclaw/openclaw.json                        │
├─────────────────────────────────────────────────────┤
│  Layer 3: 本地覆盖文件                               │
│  → ~/.openclaw/openclaw.local.json                  │
├─────────────────────────────────────────────────────┤
│  Layer 4: 项目级配置                                 │
│  → ./.openclaw.json (当前目录)                       │
├─────────────────────────────────────────────────────┤
│  Layer 5: 环境变量                                   │
│  → OPENCLAW_* 系列变量                              │
├─────────────────────────────────────────────────────┤
│  Layer 6: 命令行参数 (最顶层)                        │
│  → --config, --verbose 等                           │
└─────────────────────────────────────────────────────┘
```

### 优先级详解

| 优先级 | 来源 | 覆盖能力 | 典型使用场景 |
|-------|------|---------|-------------|
| 1 (最高) | CLI Flags | 完全覆盖 | 临时调整单次运行 |
| 2 | 环境变量 | 覆盖特定字段 | CI/CD 流水线 |
| 3 | 项目配置 | 覆盖全局设置 | 团队项目规范 |
| 4 | 本地覆盖 | 覆盖敏感信息 | 个人 API 密钥 |
| 5 | 全局配置 | 基础设置 | 个人习惯偏好 |
| 6 (最低) | 系统默认 | 保底方案 | 新用户初始值 |

### 实战演示：优先级效果

假设你的全局配置设置了深色主题：

```json
// ~/.openclaw/openclaw.json
{
  "cli": {
    "theme": "dark"
  }
}
```

**场景一**：临时使用浅色主题
```bash
openclaw status --theme=light
# 结果：浅色主题生效（CLI 参数优先级最高）
```

**场景二**：在当前会话切换主题
```bash
export OPENCLAW_CLI_THEME=light
openclaw status
# 结果：浅色主题生效（环境变量覆盖全局配置）
```

**场景三**：项目强制使用特定主题
```json
// ./my-project/.openclaw.json
{
  "cli": {
    "theme": "high-contrast"
  }
}
```
```bash
cd my-project
openclaw status
# 结果：高对比度主题生效（项目配置覆盖全局）
```

---

## 环境变量覆盖机制

环境变量是 OpenClaw 的"即时通讯方式"，让你无需修改文件就能改变行为。

### 命名规则

所有 OpenClaw 环境变量都以 `OPENCLAW_` 为前缀，字段层级用下划线连接：

```
配置路径: identity.name
环境变量: OPENCLAW_IDENTITY_NAME

配置路径: workspace.default_path
环境变量: OPENCLAW_WORKSPACE_PATH

配置路径: cli.theme
环境变量: OPENCLAW_CLI_THEME
```

### 常用环境变量速查表

| 环境变量 | 对应配置 | 示例值 | 使用场景 |
|---------|---------|-------|---------|
| `OPENCLAW_IDENTITY_NAME` | `identity.name` | "CI Bot" | 自动化脚本 |
| `OPENCLAW_IDENTITY_EMAIL` | `identity.email` | "ci@company.com" | Git 提交 |
| `OPENCLAW_WORKSPACE_PATH` | `workspace.default_path` | "/tmp/build" | 临时目录 |
| `OPENCLAW_WORKSPACE_EDITOR` | `workspace.editor` | "vim" | 服务器环境 |
| `OPENCLAW_CLI_THEME` | `cli.theme` | "light" | 演示场合 |
| `OPENCLAW_CLI_VERBOSE` | `cli.verbose` | "true" | 调试模式 |
| `OPENCLAW_CONFIG_PATH` | 配置文件位置 | "/custom/path" | 多配置管理 |
| `OPENCLAW_PROFILE` | 激活的 Profile | "work" | 快速切换身份 |

### 在 Shell 配置中设置

让环境变量永久生效：

```bash
# ~/.bashrc 或 ~/.zshrc

# 工作电脑使用公司邮箱
export OPENCLAW_IDENTITY_EMAIL="wang@company.com"

# 默认使用 VS Code 打开项目
export OPENCLAW_WORKSPACE_EDITOR="vscode"

# 启用详细日志，方便排查问题
export OPENCLAW_CLI_VERBOSE="true"
```

```bash
# 使配置生效
source ~/.bashrc  # 或 source ~/.zshrc
```

---

## 完整配置示例

### 新手入门版

适合第一次使用 OpenClaw 的用户：

```json
{
  "version": "1.0",
  "identity": {
    "name": "小王",
    "email": "wang@example.com"
  },
  "workspace": {
    "default_path": "~/projects"
  }
}
```

### 高级用户版

包含完整功能的配置：

```json
{
  "version": "1.0",
  "identity": {
    "name": "王小明",
    "email": "wangxm@example.com",
    "username": "wangxm_dev",
    "bio": "热爱开源的全栈工程师"
  },
  "workspace": {
    "default_path": "~/workspace",
    "editor": "cursor",
    "editor_args": ["--reuse-window"],
    "auto_open": true,
    "auto_init": true,
    "hooks": {
      "pre_init": "echo '🦞 龙虾助手正在初始化项目...'",
      "post_init": "git init && git add . && git commit -m 'Initial commit by OpenClaw'",
      "on_error": "notify-send 'OpenClaw 遇到错误' '请检查终端输出'"
    },
    "exclude": [
      "node_modules",
      ".git",
      "dist",
      "build",
      "*.log",
      ".DS_Store"
    ]
  },
  "cli": {
    "theme": "dracula",
    "verbose": false,
    "no_color": false,
    "pagination": true
  },
  "profiles": {
    "work": {
      "identity": {
        "email": "wangxm@company.com"
      },
      "workspace": {
        "default_path": "~/work-projects",
        "editor": "vscode"
      }
    },
    "personal": {
      "identity": {
        "email": "wangxm@personal.dev"
      },
      "workspace": {
        "default_path": "~/personal-projects",
        "editor": "cursor"
      }
    }
  }
}
```

---

## 故障排查：当龙虾"迷路"时

### 问题一：配置文件找不到

**症状**：
```
$ openclaw status
Error: Configuration file not found at ~/.openclaw/openclaw.json
```

**诊断对话**：
```
🦞 龙虾："我找不到你的户口本！可能是第一次使用？"
小王："是的，我刚安装好。"
🦞 龙虾："没问题，让我帮你创建一个。运行 'openclaw onboard' 即可。"
```

**解决方案**：
```bash
# 运行配置向导
openclaw onboard

# 或者手动创建目录和文件
mkdir -p ~/.openclaw
touch ~/.openclaw/openclaw.json
```

### 问题二：JSON 语法错误

**症状**：
```
$ openclaw status
Error: Failed to parse ~/.openclaw/openclaw.json
  → Unexpected token } in JSON at position 247
```

**诊断对话**：
```
🦞 龙虾："你的户口本上有涂改痕迹...第 247 个字符那里好像多了一个逗号？"
小王："啊，我刚才手动编辑了配置。"
🦞 龙虾："JSON 对格式要求很严格。我可以帮你检查："
```

**解决方案**：
```bash
# 验证配置语法
openclaw config validate

# 自动修复常见问题
openclaw config fix

# 或者使用在线 JSON 校验工具
# https://jsonlint.com/
```

### 问题三：配置不生效

**症状**：修改了配置但 OpenClaw 仍然使用旧设置。

**诊断对话**：
```
小王："我把主题改成 light 了，怎么还是 dark？"
🦞 龙虾："让我看看配置加载情况..."
🦞 龙虾："啊，发现了！环境变量 OPENCLAW_CLI_THEME=dark 覆盖了你的文件设置。"
小王："原来如此，优先级的问题。"
```

**排查命令**：
```bash
# 查看配置加载追踪
openclaw config debug

# 查看特定配置项的来源
openclaw config debug cli.theme

# 输出示例：
# Layer 1 (default): dark
# Layer 2 (~/.openclaw/openclaw.json): light
# Layer 3 (env: OPENCLAW_CLI_THEME): dark ← 最终生效
```

---

## 最佳实践清单

- [ ] **首次配置**：运行 `openclaw onboard` 完成基础设置
- [ ] **版本声明**：始终在配置文件中包含 `"version": "1.0"`
- [ ] **定期备份**：使用 `openclaw config export > backup.json` 备份
- [ ] **敏感隔离**：将 API 密钥等放入 `openclaw.local.json` 并不加入 Git
- [ ] **项目定制**：在团队项目根目录放置 `.openclaw.json` 统一规范
- [ ] **验证习惯**：修改配置后运行 `openclaw config validate` 检查
- [ ] **环境活用**：在 CI/CD 中使用环境变量覆盖个人设置

---

## 小结

配置文件是 OpenClaw 理解你的"桥梁"。通过合理组织 `openclaw.json`，你可以：

1. **建立身份**：让龙虾知道"我是谁"
2. **设定工作区**：告诉龙虾"在哪里工作"
3. **个性化交互**：调整龙虾的"沟通方式"
4. **多环境切换**：在不同场景下使用不同"身份"

记住 OpenClaw 的配置优先级，善用环境变量和项目级配置，你的龙虾助手就能在任何场景下都表现得恰到好处。
