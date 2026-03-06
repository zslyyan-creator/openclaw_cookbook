# CLI 命令大全

OpenClaw 提供了强大的命令行工具，用于管理项目、运行代理和调试。

## 核心命令

| 命令 | 描述 | 示例 |
| :--- | :--- | :--- |
| `openclaw init` | 初始化一个新的 OpenClaw 项目 | `openclaw init my-project` |
| `openclaw run` | 启动 OpenClaw 代理 | `openclaw run --agent developer` |
| `openclaw skill` | 管理和调用技能 | `openclaw skill install git-master` |
| `openclaw config` | 查看或修改配置 | `openclaw config set model gpt-4` |
| `openclaw status` | 查看当前代理状态 | `openclaw status` |
| `openclaw stop` | 停止正在运行的代理 | `openclaw stop` |

---

## 命令详解

### `openclaw init [path]`

初始化项目结构，生成 `openclaw.json` 和必要的目录。

**选项：**
- `--template <name>`: 使用特定模板初始化（如 `minimal`, `full`）。
- `--force`: 如果目录已存在，强制覆盖。

**示例：**
```bash
openclaw init . --template minimal
```

### `openclaw run`

启动代理执行任务。

**选项：**
- `-a, --agent <name>`: 指定要运行的代理类型。
- `-m, --message <text>`: 直接传递初始指令。
- `--interactive`: 开启交互模式（默认）。
- `--background`: 在后台运行。

**示例：**
```bash
openclaw run --agent coder --message "修复所有 lint 错误"
```

### `openclaw skill`

技能管理子命令。

**子命令：**
- `list`: 列出已安装的技能。
- `install <name>`: 从 ClawHub 安装技能。
- `remove <name>`: 卸载技能。
- `update <name>`: 更新技能到最新版本。

**示例：**
```bash
openclaw skill install playwright
```

### `openclaw config`

管理 `openclaw.json` 配置。

**子命令：**
- `get <key>`: 获取配置项的值。
- `set <key> <value>`: 设置配置项的值。
- `list`: 列出所有配置。

**示例：**
```bash
openclaw config set provider.openai.api_key "sk-..."
```

### `openclaw logs`

查看代理运行日志。

**选项：**
- `-f, --follow`: 实时查看日志输出。
- `-n, --lines <number>`: 显示最后 N 行日志。

**示例：**
```bash
openclaw logs -f
```

---

## 全局选项

这些选项适用于所有命令：

- `--verbose`: 输出详细调试信息。
- `--json`: 以 JSON 格式输出结果。
- `--help`: 显示帮助信息。
- `--version`: 显示版本号。

