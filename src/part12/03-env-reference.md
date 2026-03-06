# 环境变量参考

OpenClaw 支持通过环境变量配置敏感信息（如 API 密钥）和全局系统行为。环境变量的优先级高于 `openclaw.json` 中的对应字段。

## API 密钥与认证

| 变量名 | 描述 | 示例 |
| :--- | :--- | :--- |
| `OPENAI_API_KEY` | OpenAI API 密钥 | `sk-proj-...` |
| `ANTHROPIC_API_KEY` | Anthropic API 密钥 | `sk-ant-...` |
| `GOOGLE_API_KEY` | Google Gemini API 密钥 | `AIza...` |
| `MISTRAL_API_KEY` | Mistral AI API 密钥 | `...` |
| `OPENCLAW_AUTH_TOKEN` | 访问 OpenClaw 远程服务时的认证 Token | `oc_...` |

---

## 系统路径与目录

| 变量名 | 描述 | 默认值 |
| :--- | :--- | :--- |
| `OPENCLAW_HOME` | OpenClaw 配置和数据的根目录 | `~/.openclaw` |
| `OPENCLAW_CONFIG_PATH` | 指定 `openclaw.json` 的绝对路径 | `$OPENCLAW_HOME/openclaw.json` |
| `OPENCLAW_SKILLS_DIR` | 自定义技能脚本的存放目录 | `$OPENCLAW_HOME/skills` |
| `OPENCLAW_LOG_DIR` | 日志文件存放目录 | `$OPENCLAW_HOME/logs` |

---

## 运行环境配置

| 变量名 | 描述 | 可选值 |
| :--- | :--- | :--- |
| `OPENCLAW_ENV` | 运行环境 | `development`, `production`, `test` |
| `OPENCLAW_LOG_LEVEL` | 日志详细程度 | `debug`, `info`, `warn`, `error` |
| `OPENCLAW_PORT` | Web 界面或 API 服务的端口 | `3000` |
| `OPENCLAW_HOST` | 服务绑定的主机地址 | `127.0.0.1` |

---

## 网络与代理

| 变量名 | 描述 | 示例 |
| :--- | :--- | :--- |
| `HTTP_PROXY` | HTTP 代理服务器 | `http://127.0.0.1:7890` |
| `HTTPS_PROXY` | HTTPS 代理服务器 | `http://127.0.0.1:7890` |
| `NO_PROXY` | 不经过代理的主机列表 | `localhost,127.0.0.1` |

---

## 提示词与模型微调

| 变量名 | 描述 |
| :--- | :--- |
| `OPENCLAW_SYSTEM_PROMPT_PREFIX` | 强制添加到所有代理 System Prompt 前的文本 |
| `OPENCLAW_DEFAULT_MODEL` | 当配置中未指定模型时使用的默认模型 |
