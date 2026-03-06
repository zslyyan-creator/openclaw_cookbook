# 命令行配置工具：与龙虾的"直接对话"

> **本章故事**：想象你有一位助手，你可以直接对 TA 说"把名字改成张三"，而不需要亲自去翻档案柜修改资料。OpenClaw 的 CLI 配置工具就是让你能够直接与龙虾助手"对话"来管理配置。

## 开篇故事：手动编辑的烦恼

小陈刚接触 OpenClaw，想要修改自己的邮箱地址。他打开配置文件，却发现：

```bash
$ cat ~/.openclaw/openclaw.json
{
  "version": "1.0",
  "identity": {
    "name": "小陈",
    "email": "old@email.com"
  },
  ...
}
```

"哎呀，我要改 email，但是 JSON 格式好严格，万一改错了怎么办？"小陈正犹豫着，他的朋友走了过来。

```
朋友："你在干嘛呢？"
小陈："我想改 OpenClaw 的邮箱配置。"
朋友："直接命令行改啊！"
小陈："啊？可以直接改？"
朋友："当然，运行 'openclaw config set identity.email 新邮箱' 就行了。"
小陈："这么简单！"
```

这就是 CLI 配置工具的便捷之处。

---

## 查看配置：询问龙虾"当前设置"

### 列出所有配置

想知道龙虾记住了哪些信息？直接问它：

```bash
$ openclaw config list

🦞 当前配置一览：

identity:
  name: 小陈
  email: chen@example.com
  username: chen_dev

workspace:
  default_path: ~/projects
  editor: vscode
  auto_open: true

cli:
  theme: dark
  verbose: false
```

### 获取特定配置项

只想知道某个具体信息？精准提问：

```bash
$ openclaw config get identity.name
小陈

$ openclaw config get workspace.editor
vscode

$ openclaw config get cli.theme
dark
```

### 带路径的嵌套查询

对于嵌套的配置，使用点号路径：

```bash
$ openclaw config get workspace.hooks.post_init
git init && git add . && git commit -m "Initial"

$ openclaw config get profiles.work.identity.email
work@company.com
```

### 查看配置来源

想知道某个设置是从哪里来的？

```bash
$ openclaw config list --sources

🦞 配置来源追踪：

identity.name: "小陈"
  → 来源: ~/.openclaw/openclaw.json

workspace.editor: "cursor"
  → 来源: 环境变量 OPENCLAW_WORKSPACE_EDITOR

cli.verbose: true
  → 来源: 项目级 .openclaw.json
```

---

## 修改配置：直接告诉龙虾"改成这样"

### 设置配置项

修改配置就像给助手下指令：

```bash
# 修改姓名
$ openclaw config set identity.name "陈小明"
✓ 已更新 identity.name: 陈小明

# 修改邮箱
$ openclaw config set identity.email "xiaoming@newcompany.com"
✓ 已更新 identity.email: xiaoming@newcompany.com

# 修改编辑器
$ openclaw config set workspace.editor "cursor"
✓ 已更新 workspace.editor: cursor

# 修改主题
$ openclaw config set cli.theme "light"
✓ 已更新 cli.theme: light
```

### 设置复杂类型的值

对于数组或对象，使用 JSON 格式：

```bash
# 设置数组
$ openclaw config set workspace.exclude '["node_modules", ".git", "dist"]'
✓ 已更新 workspace.exclude

# 设置对象
$ openclaw config set workspace.hooks '{"post_init": "npm install"}'
✓ 已更新 workspace.hooks
```

### 批量设置

一次性修改多个配置：

```bash
$ openclaw config set \
  identity.name="陈小明" \
  identity.email="xiaoming@example.com" \
  workspace.editor="vscode" \
  cli.theme="dracula"

✓ 已更新 4 个配置项
```

---

## 移除配置：让龙虾"忘掉"某些设置

### 删除单个配置项

```bash
# 删除 bio 字段
$ openclaw config unset identity.bio
✓ 已移除 identity.bio

# 删除特定 hook
$ openclaw config unset workspace.hooks.on_error
✓ 已移除 workspace.hooks.on_error
```

### 移除后的行为

| 操作 | 结果 | 示例 |
|-----|------|------|
| unset 字段 | 恢复默认值或 null | `identity.bio` → null |
| unset 数组元素 | 移除指定索引 | `exclude[2]` → 删除第3个 |
| unset 对象字段 | 删除该键 | `hooks.post_init` → 删除 |

### 对话示例

```
小陈："我之前设置了 on_error hook，现在想删掉。"
🦞 龙虾："明白，这就帮你移除："

$ openclaw config unset workspace.hooks.on_error
✓ 已移除 workspace.hooks.on_error

🦞 龙虾："搞定！现在出错时我不会发送通知了。"
```

---

## 配置初始化：第一次"认识"龙虾

### 创建默认配置

新用户第一次使用？一键生成基础配置：

```bash
$ openclaw config init

🦞 欢迎使用 OpenClaw！
   正在为你创建默认配置文件...

? 你的名字: 小陈
? 你的邮箱: chen@example.com
? 默认项目目录: ~/projects
? 首选编辑器: vscode

✓ 配置文件已创建: ~/.openclaw/openclaw.json

🦞 我们可以开始合作了！试试运行 'openclaw status' 看看。
```

### 强制重新初始化

如果想重置为出厂设置：

```bash
# 备份现有配置
$ openclaw config export > backup.json

# 重新初始化（会清空现有配置）
$ openclaw config init --force

⚠️  警告：这将覆盖现有配置！
   已备份到: ~/.openclaw/openclaw.json.bak

? 确认继续? (y/N) y
✓ 已重新初始化配置
```

---

## 交互式配置向导：龙虾带你"填表"

### 启动向导

不喜欢命令行？试试交互式界面：

```bash
$ openclaw config wizard

🦞 OpenClaw 配置向导
   我会引导你完成所有重要设置

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📋 步骤 1/5: 身份信息

? 你的名字: ████████
? 你的邮箱: ████████
? 个人简介（可选）: ████████

[完成] → 下一步

📋 步骤 2/5: 工作空间

? 默认项目目录: ~/projects
? 首选编辑器:
  ◉ VS Code
    Cursor
    Vim
    Sublime Text

📋 步骤 3/5: CLI 偏好

? 界面主题: dark
? 详细输出模式: No

... (更多步骤)

✓ 配置完成！已保存到 ~/.openclaw/openclaw.json
```

### 向导模式对比

| 方式 | 适用场景 | 优势 |
|-----|---------|------|
| `config init` | 快速开始 | 只需回答几个关键问题 |
| `config wizard` | 完整配置 | 引导式体验，不会遗漏 |
| 手动编辑 | 精细调整 | 完全控制，适合高级用户 |
| CLI 命令 | 日常修改 | 快速精准，可脚本化 |

---

## 导出与导入：配置"搬家"

### 导出配置

备份或迁移配置：

```bash
# 导出到标准输出
$ openclaw config export
{
  "version": "1.0",
  "identity": { ... },
  "workspace": { ... }
}

# 导出到文件
$ openclaw config export > my-openclaw-config.json

# 导出特定 profile
$ openclaw config export --profile work > work-config.json

# 导出（去除敏感信息）
$ openclaw config export --redact > safe-to-share.json
```

### 导入配置

在新环境恢复配置：

```bash
# 从文件导入
$ openclaw config import my-config.json
✓ 已导入配置

# 导入并合并（不覆盖现有配置）
$ openclaw config import --merge new-settings.json
✓ 已合并配置

# 从 URL 导入（团队共享配置）
$ openclaw config import https://company.com/openclaw-team-config.json
✓ 已从网络导入配置
```

### 实战场景：换电脑迁移

```
旧电脑：
$ openclaw config export > openclaw-backup.json
$ scp openclaw-backup.json new-machine:~/

新电脑：
$ openclaw config init  # 先初始化目录
$ openclaw config import ~/openclaw-backup.json
✓ 配置已恢复

🦞 龙虾："欢迎回来！所有设置都同步好了。"
```

---

## 环境变量辅助：查看"当前语境"

### 列出所有相关环境变量

```bash
$ openclaw config env

🦞 当前环境变量：

OPENCLAW_IDENTITY_NAME=小陈
OPENCLAW_WORKSPACE_PATH=/home/chen/projects
OPENCLAW_EDITOR=cursor
OPENCLAW_PROFILE=work

未设置（使用默认值）：
  - OPENCLAW_IDENTITY_EMAIL
  - OPENCLAW_CLI_THEME
  - OPENCLAW_CONFIG_PATH
```

### 生成环境变量导出脚本

```bash
$ openclaw config env --export

# 复制以下命令到 .bashrc 或 .zshrc:
export OPENCLAW_IDENTITY_NAME="小陈"
export OPENCLAW_WORKSPACE_PATH="/home/chen/projects"
export OPENCLAW_EDITOR="cursor"
```

---

## CLI 配置命令速查表

| 命令 | 作用 | 示例 |
|-----|------|------|
| `openclaw config list` | 列出所有配置 | 查看完整配置 |
| `openclaw config list --sources` | 查看配置来源 | 排查配置优先级 |
| `openclaw config get <key>` | 获取特定配置 | `get identity.name` |
| `openclaw config set <key> <value>` | 设置配置 | `set cli.theme light` |
| `openclaw config unset <key>` | 删除配置项 | `unset identity.bio` |
| `openclaw config init` | 初始化配置 | 新用户首次使用 |
| `openclaw config wizard` | 交互式向导 | 引导式配置 |
| `openclaw config export` | 导出配置 | 备份或分享 |
| `openclaw config import <file>` | 导入配置 | 恢复或迁移 |
| `openclaw config env` | 查看环境变量 | 检查当前环境 |
| `openclaw config validate` | 验证配置 | 检查语法错误 |

---

## 故障排查：CLI 工具使用问题

### 问题一：设置配置时报错

**症状**：
```bash
$ openclaw config set identity.email "invalid-email"
Error: Invalid email format
```

**解决**：
```bash
# 检查格式要求
openclaw config help identity.email

# 使用正确的邮箱格式
openclaw config set identity.email "valid@example.com"
```

### 问题二：配置不生效

**症状**：设置了配置但没有变化。

**排查对话**：
```
小陈："我设置了主题，但界面还是暗色的。"
🦞 龙虾："让我检查一下配置加载情况..."

$ openclaw config debug cli.theme
Layer 1 (default): dark
Layer 2 (~/.openclaw/openclaw.json): light
Layer 3 (env OPENCLAW_CLI_THEME): dark ← 生效中

🦞 龙虾："发现了！环境变量 OPENCLAW_CLI_THEME=dark 覆盖了你的设置。"

小陈："啊，我之前在 .bashrc 里设置了。"
🦞 龙虾："取消那个环境变量，或者手动删除该变量即可："

$ unset OPENCLAW_CLI_THEME
```

### 问题三：导出导入失败

**症状**：
```bash
$ openclaw config import broken-config.json
Error: Invalid JSON format at line 15
```

**解决**：
```bash
# 验证 JSON 文件
jsonlint broken-config.json

# 或者使用 OpenClaw 的修复功能
openclaw config fix broken-config.json

# 重新导出正确的配置
openclaw config export > new-config.json
```

---

## 小结

CLI 配置工具让管理 OpenClaw 配置变得像对话一样自然。你不再需要手动编辑 JSON 文件，而是可以直接：

1. **询问**：`config get` 查看当前设置
2. **指示**：`config set` 修改配置
3. **清除**：`config unset` 移除设置
4. **备份**：`config export/import` 迁移配置
5. **引导**：`config wizard` 交互式设置

就像一位贴心的助手会记住你的吩咐一样，OpenClaw 的 CLI 工具让你能够轻松地告诉龙虾助手："记住这个，忘掉那个，改成那样。"
