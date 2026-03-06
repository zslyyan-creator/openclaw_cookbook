# 配置字段完整参考

`openclaw.json` 是 OpenClaw 项目的核心配置文件。它定义了代理的行为、使用的模型、集成的技能以及系统设置。

## 根字段

| 字段 | 类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `version` | `string` | 配置文件版本 | `"1.0"` |
| `name` | `string` | 项目名称 | `""` |
| `description` | `string` | 项目简短描述 | `""` |
| `agents` | `array` | 代理配置列表 | `[]` |
| `skills` | `array` | 技能配置列表 | `[]` |
| `provider` | `object` | LLM 供应商配置 | `{}` |
| `settings` | `object` | 全局系统设置 | `{}` |

---

## 代理配置 (`agents`)

每个代理对象包含以下字段：

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `name` | `string` | 代理的唯一标识符 |
| `role` | `string` | 代理的角色定义（System Prompt 的核心） |
| `model` | `string` | 指定该代理使用的模型 |
| `temperature` | `number` | 采样温度 (0.0 - 1.0) |
| `max_tokens` | `number` | 单次响应的最大 Token 数 |
| `skills` | `array` | 该代理有权访问的技能列表 |

**示例：**
```json
{
  "name": "researcher",
  "role": "你是一个专业的市场研究员...",
  "model": "gpt-4-turbo",
  "skills": ["web-search", "pdf-parser"]
}
```

---

## 供应商配置 (`provider`)

配置不同 LLM 供应商的 API 密钥和端点。

### `openai`
- `api_key`: OpenAI API 密钥。
- `base_url`: 自定义 API 端点（可选）。
- `organization`: 组织 ID（可选）。

### `anthropic`
- `api_key`: Anthropic API 密钥。

### `local` (如 Ollama)
- `endpoint`: 本地模型服务地址。

---

## 技能配置 (`skills`)

| 字段 | 类型 | 描述 |
| :--- | :--- | :--- |
| `name` | `string` | 技能名称 |
| `type` | `string` | 技能类型 (`builtin`, `mcp`, `script`) |
| `path` | `string` | 脚本或 MCP 服务器的可执行路径 |
| `env` | `object` | 技能专用的环境变量 |
| `config` | `object` | 技能的自定义配置参数 |

---

## 全局设置 (`settings`)

| 字段 | 类型 | 描述 | 默认值 |
| :--- | :--- | :--- | :--- |
| `log_level` | `string` | 日志级别 (`debug`, `info`, `warn`, `error`) | `"info"` |
| `timeout` | `number` | API 请求超时时间（秒） | `60` |
| `max_iterations` | `number` | 代理解决单个任务的最大循环次数 | `10` |
| `auto_save` | `boolean` | 是否自动保存会话状态 | `true` |
