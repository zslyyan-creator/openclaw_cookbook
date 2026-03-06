# 身份与个性化配置：让龙虾了解"你是谁"

> **本章故事**：想象你请了一位新助理。如果 TA 不知道你的名字、工作风格、技术偏好，怎么能高效协作？OpenClaw 的 `identity` 配置就是为了让龙虾助手快速"认识"你。

## 开篇故事：小李的双重身份困境

小李是一名全栈开发者，白天在公司写企业级 Java 代码，晚上回家折腾个人开源项目。一天，他用 OpenClaw 创建了一个新项目：

```
🦞 龙虾："项目初始化完成！需要我帮你提交到 Git 吗？"
小李："好啊。"
🦞 龙虾："好的，使用身份 'Li <li@personal.dev>' 提交..."
小李："等等！这是公司项目，应该使用公司邮箱！"
🦞 龙虾："抱歉，我只看到你配置了一个身份。"
```

这时小李才明白，他需要为龙虾配置多个人格档案，就像演员准备不同角色的剧本一样。

---

## 身份配置的核心字段

`identity` 区块是你在 OpenClaw 世界的"名片"。

### 基础身份字段

```json
{
  "identity": {
    "name": "李明",
    "email": "liming@example.com",
    "username": "liming_dev",
    "bio": "热爱技术的全栈开发者，专注 Web 和 AI 领域"
  }
}
```

| 字段 | 类型 | 用途 | 示例 |
|-----|------|------|------|
| `name` | string | 真实姓名或昵称 | "李明", "Alex Chen" |
| `email` | string | 联系邮箱 | "liming@company.com" |
| `username` | string | 平台用户名 | GitHub、GitLab 用户名 |
| `bio` | string | 个人简介 | 用于生成的 README、文档 |

### 字段使用场景详解

**name 字段**：
```bash
# 用于 Git 提交
Git Commit: "Add feature by 李明"

# 用于代码注释
// Author: 李明
// Date: 2024-01-15

# 用于生成的 LICENSE 文件
Copyright (c) 2024 李明
```

**email 字段**：
```bash
# Git 配置自动同步
Git Config: user.email=liming@example.com

# 生成的 package.json
"author": "李明 <liming@example.com>"

# 文档联系方式
如有问题，请联系: liming@example.com
```

**username 字段**：
```bash
# 生成的 GitHub Actions 配置
- name: Deploy to GitHub Pages
  uses: liming_dev/action-gh-pages@v3

# 开源项目 README
Created by [@liming_dev](https://github.com/liming_dev)
```

**bio 字段**：
```markdown
# 自动生成的个人资料页

## 关于作者

李明 - 热爱技术的全栈开发者，专注 Web 和 AI 领域

[GitHub](https://github.com/liming_dev) • [Twitter](https://twitter.com/liming_dev)
```

---

## 个性化偏好配置

除了基本身份，你还可以告诉龙虾你的"工作习惯"。

### 开发偏好设置

```json
{
  "personalization": {
    "preferred_language": "zh-CN",
    "timezone": "Asia/Shanghai",
    "editor": "vscode",
    "theme": "dracula",
    "code_style": {
      "indent": "spaces",
      "indent_size": 2,
      "line_ending": "lf",
      "max_line_length": 100
    }
  }
}
```

### 偏好设置详解表

| 配置项 | 可选值 | 默认 | 影响范围 |
|-------|-------|------|---------|
| `preferred_language` | "zh-CN", "en-US", "ja-JP"... | "en-US" | 交互语言、文档语言 |
| `timezone` | IANA 时区格式 | 系统时区 | 日志时间戳、定时任务 |
| `editor` | "vscode", "cursor", "vim", "sublime", "intellij" | "vscode" | 项目打开方式 |
| `theme` | "dark", "light", "dracula", "monokai"... | "dark" | CLI 界面主题 |

### 代码风格配置

让龙虾生成的代码符合你的审美：

```json
{
  "personalization": {
    "code_style": {
      "language_overrides": {
        "python": {
          "indent": "spaces",
          "indent_size": 4,
          "max_line_length": 88
        },
        "javascript": {
          "indent": "spaces",
          "indent_size": 2,
          "quote_style": "single",
          "trailing_comma": "es5"
        },
        "rust": {
          "indent": "spaces",
          "indent_size": 4,
          "use_rustfmt": true
        }
      }
    }
  }
}
```

### 对话示例：风格偏好生效

```
小李："帮我生成一个 Python 函数。"
🦞 龙虾："收到！根据你的偏好，我会使用 4 空格缩进和 88 字符行宽。"

# 生成的代码：
def calculate_user_statistics(users: list[dict]) -> dict:
    """Calculate statistics for a list of user dictionaries."""
    total_users = len(users)
    active_users = sum(1 for u in users if u.get('is_active', False))
    
    return {
        'total': total_users,
        'active': active_users,
        'inactive': total_users - active_users,
    }

小李："完美，正是我喜欢的风格！"
```

---

## 动态身份切换：多重人格管理

现代开发者往往有多重身份。OpenClaw 支持灵活的身份切换。

### 场景分析：何时需要切换身份？

| 场景 | 需要的身份 | 原因 |
|-----|-----------|------|
| 公司项目开发 | 公司邮箱、内部用户名 | 合规要求、代码审计 |
| 开源项目贡献 | 个人邮箱、GitHub 用户名 | 社区识别、个人品牌 |
| 客户项目交付 | 客户指定身份 | 合同要求、版权归属 |
| 匿名实验项目 | 假名、临时邮箱 | 隐私保护、技术试验 |

### 方法一：项目级身份覆盖

在项目根目录创建 `.openclaw.json`：

```json
{
  "identity": {
    "name": "李明 (Company)",
    "email": "liming@company.com",
    "username": "company-liming"
  }
}
```

**效果**：进入该项目目录后，OpenClaw 自动使用项目专属身份。

### 方法二：Profile 身份档案

在全局配置中定义多个身份档案：

```json
{
  "profiles": {
    "work": {
      "identity": {
        "name": "李明",
        "email": "liming@bigcorp.com",
        "username": "liming-bigcorp",
        "bio": "BigCorp 高级工程师"
      },
      "personalization": {
        "editor": "intellij",
        "code_style": {
          "indent_size": 4
        }
      }
    },
    "personal": {
      "identity": {
        "name": "Alex Li",
        "email": "alex@opensource.dev",
        "username": "alexli_dev",
        "bio": "开源贡献者 | Web 技术爱好者"
      },
      "personalization": {
        "editor": "cursor",
        "code_style": {
          "indent_size": 2
        }
      }
    },
    "freelance": {
      "identity": {
        "name": "李明",
        "email": "freelance@liming.dev",
        "username": "liming-freelance",
        "bio": "独立开发者 | 可接外包"
      }
    }
  }
}
```

**切换 Profile**：
```bash
# 查看所有可用 Profile
openclaw config profiles list

# 切换到工作身份
openclaw config use-profile work

# 临时使用特定身份运行命令
OPENCLAW_PROFILE=personal openclaw init my-side-project
```

### 方法三：环境变量快速切换

适合脚本和 CI/CD 环境：

```bash
#!/bin/bash
# deploy-work.sh - 部署公司项目

export OPENCLAW_IDENTITY_NAME="李明"
export OPENCLAW_IDENTITY_EMAIL="liming@company.com"
export OPENCLAW_WORKSPACE_PATH="~/work-projects"

openclaw deploy --env=production
```

```bash
#!/bin/bash
# deploy-personal.sh - 部署个人博客

export OPENCLAW_IDENTITY_NAME="Alex Li"
export OPENCLAW_IDENTITY_EMAIL="alex@opensource.dev"
export OPENCLAW_WORKSPACE_PATH="~/personal-projects"

openclaw deploy --env=github-pages
```

---

## 身份配置实战对话

### 场景一：新员工入职配置

```
HR："小王，这是你的开发环境配置指南。"
小王："我看到需要设置 OpenClaw，这是什么？"

🦞 龙虾："你好！我是你的 AI 助手。让我帮你完成入职配置。"
🦞 龙虾："首先，告诉我你的名字和工号邮箱。"

小王："我叫王大力，邮箱是 wangdali@company.com"

🦞 龙虾："好的，已记录。你的 GitHub 企业账号是什么？"
小王："是 wangdali-company"

🦞 龙虾："完成！我已为你创建以下配置："

{
  "identity": {
    "name": "王大力",
    "email": "wangdali@company.com",
    "username": "wangdali-company"
  },
  "personalization": {
    "preferred_language": "zh-CN"
  }
}

🦞 龙虾："以后在公司项目中的 Git 提交都会使用这些信息。"
```

### 场景二：跨公司协作

```
小李："我现在同时在两家公司兼职，怎么办？"

🦞 龙虾："没问题，我建议你使用 Profile 功能："

# 创建 A 公司 Profile
openclaw config profile create company-a
# 编辑 ~/.openclaw/openclaw.json 添加 A 公司身份

# 创建 B 公司 Profile  
openclaw config profile create company-b
# 编辑添加 B 公司身份

🦞 龙虾："现在你可以这样使用："

# 进入 A 公司项目
cd ~/company-a/project
openclaw config use-profile company-a

# 进入 B 公司项目
cd ~/company-b/project  
openclaw config use-profile company-b

🦞 龙虾："或者让项目自动切换："

# 在 company-a 项目的 .openclaw.json
{
  "profile": "company-a"
}

# 在 company-b 项目的 .openclaw.json
{
  "profile": "company-b"
}

🦞 龙虾："这样进入目录就会自动切换到对应身份！"
```

---

## 身份配置最佳实践

### 配置组织建议

```
~/.openclaw/
├── openclaw.json           # 全局默认配置（个人身份）
├── openclaw.local.json     # 本地敏感信息（API 密钥等）
└── profiles/
    ├── work.json           # 公司身份
    ├── freelance.json      # 外包身份
    └── opensource.json     # 开源身份
```

### 安全注意事项

| 风险 | 解决方案 | 示例 |
|-----|---------|------|
| 公司代码用个人身份提交 | 项目级 `.openclaw.json` 强制覆盖 | `{ "identity": { "email": "work@company.com" } }` |
| 个人邮箱泄露在开源项目 | 使用专用开源邮箱 | "opensource@yourdomain.com" |
| API 密钥硬编码在配置 | 使用环境变量或 local.json | `OPENCLAW_API_KEY=xxx` |
| 身份信息同步到 Git | 将 local.json 加入 .gitignore | `echo "*.local.json" >> ~/.gitignore` |

---

## 故障排查：身份相关常见问题

### 问题一：Git 提交显示错误的作者信息

**症状**：
```bash
$ git log
Author: Unknown User <unknown@example.com>
Date:   Mon Jan 15 10:30:00 2024
```

**排查步骤**：
```bash
# 1. 检查 OpenClaw 身份配置
openclaw config get identity

# 2. 检查 Git 配置
git config user.name
git config user.email

# 3. 检查项目级覆盖
cat .openclaw.json | grep identity

# 4. 检查环境变量
echo $OPENCLAW_IDENTITY_NAME
echo $OPENCLAW_IDENTITY_EMAIL
```

**解决方案**：
```bash
# 手动同步 Git 配置
openclaw config sync-to-git

# 或手动设置
openclaw config set identity.name "你的姓名"
openclaw config set identity.email "your@email.com"
```

### 问题二：Profile 切换不生效

**症状**：切换 Profile 后配置没有变化。

**排查对话**：
```
小王："我切换到 work Profile 了，但邮箱还是个人的。"
🦞 龙虾："让我检查一下配置加载情况..."

$ openclaw config debug identity.email
Layer 1 (default): null
Layer 2 (~/.openclaw/openclaw.json): personal@example.com
Layer 3 (project .openclaw.json): work@company.com ← 生效中

🦞 龙虾："奇怪，项目配置应该生效了。你确定保存了文件吗？"
小王："啊，我忘了保存！"
```

---

## 快速参考：身份配置命令速查

```bash
# 查看当前身份
openclaw config get identity

# 设置姓名
openclaw config set identity.name "你的姓名"

# 设置邮箱
openclaw config set identity.email "your@email.com"

# 查看所有 Profile
openclaw config profiles list

# 创建新 Profile
openclaw config profile create <name>

# 切换 Profile
openclaw config use-profile <name>

# 导出当前身份配置
openclaw config get identity > identity-backup.json

# 同步身份到 Git
git config user.name "$(openclaw config get identity.name)"
git config user.email "$(openclaw config get identity.email)"
```

---

## 小结

身份配置让 OpenClaw 从"通用助手"变成"专属搭档"。通过合理设置：

1. **建立身份**：让龙虾认识你是谁
2. **表达偏好**：告诉龙虾你喜欢的工作方式
3. **多身份管理**：在不同场景下切换合适的人格
4. **自动同步**：与 Git、编辑器等其他工具保持一致的个人信息

就像一位优秀的助理会记住老板的喜好和习惯一样，配置好身份的 OpenClaw 会成为你真正贴心的开发伙伴。
