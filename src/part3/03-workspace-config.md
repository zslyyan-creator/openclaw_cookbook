# 工作空间设置：打造龙虾的"专属办公室"

> **本章故事**：想象你雇佣了一位新同事。为了让 TA 高效工作，你需要提供合适的办公环境：办公桌、电脑、工具、文件柜，还有工作流程说明。OpenClaw 的 `workspace` 配置就是为你的龙虾助手布置这样一个"虚拟办公室"。

## 开篇故事：混乱办公桌的教训

小张是一名自由开发者，他的电脑桌面总是堆满了各种文件夹和项目。一天，他让 OpenClaw 创建一个新项目：

```
小张："帮我创建一个 React 项目。"
🦞 龙虾："好的，请问要创建在哪里？"
小张："就...随便放吧。"
🦞 龙虾："收到，已创建在 ~/Desktop/random-stuff/new-project-v3-final/..."

一周后...

小张："那个 React 项目在哪？"
🦞 龙虾："在 ~/Desktop/random-stuff/new-project-v3-final/"
小张："等等，我好像还建过一个 new-project-v2 和 new-project-v2-backup？"
🦞 龙虾："是的，它们在 ~/Desktop/more-stuff/ 和 ~/Downloads/temp/"

小张："天哪，我完全乱了！"
🦞 龙虾："建议设置一个统一的项目根目录，我会帮你整理得井井有条。"
```

这就是 `workspace.default_path` 的重要性。

---

## 默认项目根目录：你的"主办公桌"

`workspace.default_path` 定义了所有新项目的"默认落脚点"。

### 基础配置

```json
{
  "workspace": {
    "default_path": "~/projects",
    "auto_init": true,
    "auto_cd": false
  }
}
```

### 字段说明表

| 字段 | 类型 | 默认值 | 作用 |
|-----|------|-------|------|
| `default_path` | string | `~` (用户主目录) | 新项目默认创建位置 |
| `auto_init` | boolean | `false` | 进入目录时自动初始化 OpenClaw |
| `auto_cd` | boolean | `false` | 创建项目后自动进入目录 |

### 推荐的目录结构

```
~/workspace/                    # 主工作区
├── clients/                    # 客户项目
│   ├── client-a/
│   ├── client-b/
│   └── client-c/
├── company/                    # 公司项目
│   ├── backend-api/
│   ├── frontend-dashboard/
│   └── mobile-app/
├── personal/                   # 个人项目
│   ├── my-blog/
│   ├── side-project/
│   └── experiments/
├── opensource/                 # 开源贡献
│   ├── react-fork/
│   └── vue-plugin/
└── archive/                    # 归档项目
    ├── 2023-projects/
    └── 2022-projects/
```

### 对应配置

```json
{
  "workspace": {
    "default_path": "~/workspace/personal",
    "profiles_path": {
      "work": "~/workspace/company",
      "freelance": "~/workspace/clients",
      "opensource": "~/workspace/opensource"
    }
  }
}
```

### 实战对话：设置工作区

```
🦞 龙虾："欢迎设置你的虚拟办公室！建议先规划好目录结构。"

小张："我平时有个人项目、公司项目，还有偶尔的外包，怎么安排比较好？"

🦞 龙虾："建议这样规划："

~/workspace/
├── personal/     ← 你的兴趣爱好项目
├── company/      ← 公司工作项目  
└── freelance/    ← 外包客户项目

🦞 龙虾："这样分类清晰，备份策略也可以不同。"

小张："好主意！那默认路径设在哪里？"

🦞 龙虾："建议设为 personal，因为公司项目通常有固定位置。配置如下："

{
  "workspace": {
    "default_path": "~/workspace/personal",
    "auto_init": true
  }
}

🦞 龙虾："设置 auto_init 后，每次进入项目目录，我会自动检测并加载相应的配置。"
```

---

## 编辑器集成：选择你的"主要工具"

OpenClaw 可以与你喜欢的编辑器无缝协作。

### 支持的编辑器

| 编辑器 | 标识符 | 特点 |
|-------|-------|------|
| Visual Studio Code | `vscode` | 最流行的选择，插件丰富 |
| Cursor | `cursor` | AI 原生编辑器，与 OpenClaw 配合极佳 |
| Vim | `vim` | 终端环境首选，服务器必备 |
| Neovim | `nvim` | 现代 Vim 体验 |
| Emacs | `emacs` | 编辑器之神，可扩展性极强 |
| Sublime Text | `sublime` | 轻量快速 |
| IntelliJ IDEA | `intellij` | Java/Kotlin 开发首选 |
| WebStorm | `webstorm` | 前端开发专业工具 |

### 编辑器配置详解

```json
{
  "workspace": {
    "editor": "vscode",
    "editor_args": ["--new-window", "--goto"],
    "auto_open": true,
    "auto_focus": true
  }
}
```

### 参数说明

| 参数 | 类型 | 示例 | 作用 |
|-----|------|------|------|
| `editor` | string | `"vscode"` | 默认编辑器 |
| `editor_args` | array | `["--new-window"]` | 启动参数 |
| `auto_open` | boolean | `true` | 创建项目后自动打开 |
| `auto_focus` | boolean | `true` | 打开后自动聚焦编辑器 |

### 不同编辑器的配置示例

**VS Code 配置**：
```json
{
  "workspace": {
    "editor": "vscode",
    "editor_args": ["--reuse-window"],
    "auto_open": true
  }
}
```

**Cursor 配置**（AI 增强）：
```json
{
  "workspace": {
    "editor": "cursor",
    "editor_args": ["--new-window"],
    "auto_open": true,
    "ai_integration": {
      "sync_context": true,
      "share_project_info": true
    }
  }
}
```

**Vim 配置**（服务器环境）：
```json
{
  "workspace": {
    "editor": "vim",
    "editor_args": ["+set nu"],
    "auto_open": false,
    "terminal_only": true
  }
}
```

### 编辑器切换对话

```
小张："我在公司用 VS Code，在家用 Cursor，怎么配置？"

🦞 龙虾："可以用 Profile 功能区分："

{
  "profiles": {
    "work": {
      "workspace": {
        "editor": "vscode",
        "editor_args": ["--reuse-window"]
      }
    },
    "home": {
      "workspace": {
        "editor": "cursor",
        "editor_args": ["--new-window"]
      }
    }
  }
}

🦞 龙虾："或者根据项目类型自动选择："

{
  "workspace": {
    "editor_rules": [
      {
        "pattern": "**/java/**",
        "editor": "intellij"
      },
      {
        "pattern": "**/frontend/**",
        "editor": "cursor"
      },
      {
        "pattern": "**/backend/**",
        "editor": "vscode"
      }
    ]
  }
}

小张："太智能了！"
```

---

## 自动化钩子 (Hooks)：设置"工作流程"

Hooks 让 OpenClaw 在特定时刻自动执行命令，就像办公室里的自动化流程。

### 钩子类型一览

| 钩子名称 | 触发时机 | 典型用途 |
|---------|---------|---------|
| `pre_init` | 项目初始化前 | 检查前置条件、环境验证 |
| `post_init` | 项目初始化后 | 安装依赖、初始化 Git |
| `pre_command` | 执行命令前 | 权限检查、资源准备 |
| `post_command` | 执行命令后 | 清理工作、通知发送 |
| `on_error` | 发生错误时 | 错误日志、告警通知 |
| `on_success` | 操作成功时 | 发送通知、启动后续任务 |

### 完整 Hooks 配置示例

```json
{
  "workspace": {
    "hooks": {
      "pre_init": "echo '🦞 准备创建新项目...'",
      "post_init": [
        "git init",
        "git add .",
        "git commit -m 'Initial commit by OpenClaw'",
        "npm install",
        "echo '✓ 项目初始化完成'"
      ],
      "on_error": [
        "notify-send 'OpenClaw 错误' '请检查终端'",
        "echo $(date): Error occurred >> ~/.openclaw/error.log"
      ],
      "on_success": "notify-send 'OpenClaw' '任务完成!'"
    }
  }
}
```

### 实战场景配置

**前端项目初始化**：
```json
{
  "workspace": {
    "hooks": {
      "post_init": [
        "npm install",
        "npm run lint:fix",
        "git init",
        "git add .",
        "git commit -m 'chore: initial commit'",
        "code ."
      ]
    }
  }
}
```

**Python 项目初始化**：
```json
{
  "workspace": {
    "hooks": {
      "post_init": [
        "python -m venv venv",
        "source venv/bin/activate && pip install -r requirements.txt",
        "git init",
        "pre-commit install",
        "git add .",
        "git commit -m 'Initial commit'"
      ]
    }
  }
}
```

**企业项目安全检查**：
```json
{
  "workspace": {
    "hooks": {
      "pre_init": "check-vpn-status.sh",
      "post_init": [
        "security-scan.sh",
        "git init",
        "git-secrets --install"
      ],
      "on_error": "notify-slack.sh 'Project init failed'"
    }
  }
}
```

---

## 排除规则 (Exclusions)：整理"文件柜"

告诉 OpenClaw 哪些文件/目录可以忽略，避免在搜索、同步等操作中处理无关内容。

### 基础排除配置

```json
{
  "workspace": {
    "exclude": [
      "node_modules",
      ".git",
      "dist",
      "build",
      "*.log",
      ".DS_Store",
      "__pycache__",
      "*.pyc",
      ".env",
      ".env.local"
    ]
  }
}
```

### 排除规则详解

| 模式 | 匹配 | 示例 |
|-----|------|------|
| 精确名称 | 完全匹配的文件/目录 | `"node_modules"` |
| 通配符 `*` | 任意字符 | `"*.log"` |
| 通配符 `**` | 任意层级目录 | `"**/temp/**"` |
| 前缀 `!` | 例外规则 | `"!important.log"` |

### 按项目类型的排除规则

**Node.js 项目**：
```json
{
  "workspace": {
    "exclude": [
      "node_modules",
      "dist",
      "build",
      ".next",
      ".nuxt",
      "coverage",
      "*.log",
      ".eslintcache"
    ]
  }
}
```

**Python 项目**：
```json
{
  "workspace": {
    "exclude": [
      "__pycache__",
      "*.pyc",
      "*.pyo",
      "*.egg-info",
      ".pytest_cache",
      ".mypy_cache",
      "venv",
      ".venv",
      "dist",
      "build"
    ]
  }
}
```

**Rust 项目**：
```json
{
  "workspace": {
    "exclude": [
      "target",
      "Cargo.lock",
      "*.rs.bk"
    ]
  }
}
```

---

## 环境变量覆盖

工作空间配置也可以通过环境变量动态调整：

| 环境变量 | 对应配置 | 使用场景 |
|---------|---------|---------|
| `OPENCLAW_WORKSPACE_PATH` | `workspace.default_path` | 临时切换工作目录 |
| `OPENCLAW_EDITOR` | `workspace.editor` | 服务器环境使用 vim |
| `OPENCLAW_AUTO_OPEN` | `workspace.auto_open` | CI 环境禁用自动打开 |

### 实战示例

```bash
# 在临时目录快速实验
export OPENCLAW_WORKSPACE_PATH="/tmp/experiments"
openclaw init test-project

# 在服务器上使用 vim
export OPENCLAW_EDITOR="vim"
export OPENCLAW_AUTO_OPEN="false"
openclaw init server-config

# CI 流水线中
export OPENCLAW_WORKSPACE_PATH="$CI_PROJECT_DIR"
export OPENCLAW_AUTO_OPEN="false"
openclaw validate-config
```

---

## 完整工作空间配置示例

### 前端开发者配置

```json
{
  "workspace": {
    "default_path": "~/workspace/frontend",
    "editor": "cursor",
    "editor_args": ["--new-window"],
    "auto_open": true,
    "auto_init": true,
    "hooks": {
      "post_init": [
        "npm install",
        "npm run prepare || true",
        "git init",
        "git add .",
        "git commit -m 'chore: initial commit'"
      ],
      "on_error": "notify-send 'OpenClaw' '项目初始化失败'"
    },
    "exclude": [
      "node_modules",
      ".next",
      ".nuxt",
      "dist",
      "build",
      "coverage",
      "*.log"
    ]
  }
}
```

### 全栈开发者配置

```json
{
  "workspace": {
    "default_path": "~/workspace/projects",
    "editor": "vscode",
    "auto_open": true,
    "profiles_path": {
      "frontend": "~/workspace/projects/frontend",
      "backend": "~/workspace/projects/backend",
      "fullstack": "~/workspace/projects/fullstack"
    },
    "hooks": {
      "pre_init": "echo '🦞 正在初始化项目...'",
      "post_init": [
        "if [ -f package.json ]; then npm install; fi",
        "if [ -f requirements.txt ]; then pip install -r requirements.txt; fi",
        "git init 2>/dev/null || true",
        "git add . 2>/dev/null || true",
        "git commit -m 'Initial commit' 2>/dev/null || true"
      ]
    },
    "exclude": [
      "node_modules",
      "dist",
      "build",
      "__pycache__",
      "*.pyc",
      "target",
      ".git",
      "*.log"
    ]
  }
}
```

---

## 故障排查：工作空间常见问题

### 问题一：项目创建到了奇怪的位置

**症状**：新项目位于意外的目录。

**排查**：
```bash
# 检查当前工作区设置
openclaw config get workspace.default_path

# 检查环境变量覆盖
echo $OPENCLAW_WORKSPACE_PATH

# 查看完整配置来源
openclaw config debug workspace.default_path
```

**解决**：
```bash
# 设置正确的默认路径
openclaw config set workspace.default_path "~/workspace"

# 或使用环境变量临时覆盖
export OPENCLAW_WORKSPACE_PATH="~/workspace"
```

### 问题二：编辑器没有自动打开

**症状**：创建项目后编辑器没有启动。

**排查对话**：
```
小张："我设置了 auto_open: true，但编辑器没反应。"
🦞 龙虾："让我检查一下..."

# 检查配置
openclaw config get workspace.auto_open
# 输出: false

🦞 龙虾："发现了！项目级的 .openclaw.json 覆盖了你的设置："

cat ./my-project/.openclaw.json
{
  "workspace": {
    "auto_open": false
  }
}

🦞 龙虾："删除这个覆盖设置，或者改为 true 即可。"
```

### 问题三：Hooks 没有执行

**症状**：配置了 post_init 但初始化后没有执行。

**排查**：
```bash
# 启用详细模式查看执行过程
openclaw init my-project --verbose

# 检查 hook 语法
openclaw config validate

# 手动测试 hook 命令
cd /tmp && bash -c "你的hook命令"
```

---

## 小结

工作空间配置让你的 OpenClaw 从"随处漂泊"变成"井井有条"。通过合理设置：

1. **统一目录结构**：所有项目各归其位
2. **编辑器集成**：一键打开，无缝协作
3. **自动化 Hooks**：减少重复操作，保持一致性
4. **智能排除**：避免无效文件干扰

就像为一位优秀员工提供舒适的办公环境一样，良好的工作空间配置能让你的龙虾助手发挥出最大效能。
