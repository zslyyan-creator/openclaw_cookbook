# OpenRouter 配置

OpenRouter 是一个统一的 AI 模型 API 平台，提供对 100+ 模型的访问，包括 Claude、GPT、Llama 等，使用单一接口即可调用多个提供商的模型。

## 获取 API Key

1. 访问 [OpenRouter](https://openrouter.ai/)
2. 注册账号（支持邮箱或 GitHub 登录）
3. 进入 Settings > Keys
4. 点击 "Create Key"
5. 复制生成的 API key

## 可用模型

OpenRouter 提供几乎所有主流模型：

| 类别 | 代表模型 |
|------|----------|
| Anthropic | anthropic/claude-3.5-sonnet, anthropic/claude-3-opus |
| OpenAI | openai/gpt-4o, openai/gpt-4-turbo, openai/gpt-3.5-turbo |
| Meta | meta-llama/llama-3.2-70b, meta-llama/llama-3.1-405b |
| Google | google/gemini-pro, google/gemini-flash-1.5 |
| Mistral | mistralai/mistral-large, mistralai/mistral-medium |
| 国产 | qwen/qwen-2.5-72b, moonshot/moonshot-v1-32k |

完整列表：[OpenRouter Models](https://openrouter.ai/models)

## 基础配置

### TOML 配置

```toml
[providers.openrouter]
api_key = "sk-or-..."
default_model = "anthropic/claude-3.5-sonnet"
```

### 环境变量方式

```bash
export OPENROUTER_API_KEY="sk-or-..."
```

配置文件：

```toml
[providers.openrouter]
api_key = "${OPENROUTER_API_KEY}"
default_model = "anthropic/claude-3.5-sonnet"
```

## 完整配置示例

```toml
[providers.openrouter]
# 认证
api_key = "${OPENROUTER_API_KEY}"

# 默认模型（使用 OpenRouter 的模型 ID 格式）
default_model = "anthropic/claude-3.5-sonnet"

# 生成参数
max_tokens = 4096
temperature = 0.7
top_p = 1.0
top_k = 40

# 可选：指定路由偏好
[providers.openrouter.routing]
# 按价格排序
sort = "price"  # "price", "throughput", "latency"
# 排除特定提供商
exclude_providers = ["together", "novita"]

# 重试配置
[providers.openrouter.retry]
max_retries = 3
base_delay = 1.0

# 超时设置
[providers.openrouter.timeout]
connect = 30
read = 300
```

## 模型选择策略

OpenRouter 的优势在于灵活切换模型：

```toml
# 按用途配置不同模型
[providers.openrouter.models.code]
model = "anthropic/claude-3.5-sonnet"
max_tokens = 8192
temperature = 0.2

[providers.openrouter.models.fast]
model = "openai/gpt-4o-mini"
max_tokens = 2048
temperature = 0.7

[providers.openrouter.models.creative]
model = "meta-llama/llama-3.1-405b"
max_tokens = 4096
temperature = 0.9

[providers.openrouter.models.vision]
model = "openai/gpt-4o"
max_tokens = 4096
enable_vision = true

[providers.openrouter.models.open_source]
model = "mistralai/mistral-large"
max_tokens = 4096
```

## 路由偏好设置

OpenRouter 支持智能路由，自动选择最优提供商：

```toml
[providers.openrouter]
api_key = "${OPENROUTER_API_KEY}"
default_model = "anthropic/claude-3.5-sonnet"

[providers.openrouter.routing]
# 排序策略
# - price: 按价格从低到高
# - throughput: 按吞吐量从高到低
# - latency: 按延迟从低到高
sort = "price"

# 只允许特定提供商
# include_providers = ["anthropic", "openai"]

# 排除特定提供商
exclude_providers = ["together"]

# 按价格范围过滤
max_price = 0.01  # 每 1K tokens 的最大价格
```

## 在 Agent 中使用

```toml
# 代码助手 - 使用 Claude
[[agents]]
name = "code-assistant"
provider = "openrouter"
model = "anthropic/claude-3.5-sonnet"
system_prompt = "You are an expert programmer."

# 快速问答 - 使用轻量级模型
[[agents]]
name = "quick-helper"
provider = "openrouter"
model = "openai/gpt-4o-mini"
system_prompt = "Provide concise answers."

# 创意写作 - 使用开源模型
[[agents]]
name = "creative-writer"
provider = "openrouter"
model = "meta-llama/llama-3.1-405b"
system_prompt = "You are a creative writer."
temperature = 0.9

# 多模态 - GPT-4 Vision
[[agents]]
name = "vision-analyzer"
provider = "openrouter"
model = "openai/gpt-4o"
enable_vision = true
```

## 价格对比

OpenRouter 通常比直接使用官方 API 更便宜：

| 模型 | OpenRouter | 官方 API |
|------|------------|----------|
| Claude 3.5 Sonnet | $3/$15 | $3/$15 |
| GPT-4o | $5/$15 | $5/$15 |
| GPT-4o-mini | $0.15/$0.6 | $0.15/$0.6 |
| Llama 3.1 405B | $2/$2.5 | N/A |
| Mistral Large | $2/$6 | $2/$6 |

## 免费模型

OpenRouter 提供部分免费模型供测试：

```toml
[providers.openrouter.models.free]
model = "meta-llama/llama-3.2-3b-instruct:free"
# 其他免费模型：
# - google/gemini-flash-1.5:free
# - mistralai/mistral-7b-instruct:free
```

注意：免费模型有速率限制，适合测试不适合生产。

## 高级功能

### 模型切换

OpenRouter 支持在一次对话中切换模型：

```python
# 先使用轻量级模型处理
response1 = client.chat.completions.create(
    model="openai/gpt-4o-mini",
    messages=[{"role": "user", "content": "分析这个需求"}]
)

# 需要深度推理时切换到更强的模型
response2 = client.chat.completions.create(
    model="anthropic/claude-3-opus",
    messages=[
        {"role": "user", "content": "分析这个需求"},
        {"role": "assistant", "content": response1.choices[0].message.content},
        {"role": "user", "content": "给出详细实现方案"}
    ]
)
```

### 回退策略

```toml
[providers.openrouter.fallback]
# 主模型失败时的备选
fallback_models = [
    "anthropic/claude-3.5-sonnet",
    "openai/gpt-4o",
    "meta-llama/llama-3.1-70b"
]
fallback_on_error = ["rate_limit", "overloaded"]
```

## 使用技巧

### 动态模型选择

根据任务复杂度自动选择模型：

```python
def select_model(task_complexity: str) -> str:
    models = {
        "low": "openai/gpt-4o-mini",
        "medium": "anthropic/claude-3.5-haiku",
        "high": "anthropic/claude-3.5-sonnet",
        "critical": "anthropic/claude-3-opus"
    }
    return models.get(task_complexity, "anthropic/claude-3.5-sonnet")
```

### 成本控制

```toml
[providers.openrouter]
api_key = "${OPENROUTER_API_KEY}"

# 简单任务用便宜模型
[providers.openrouter.models.default]
model = "openai/gpt-4o-mini"

# 只在必要时用昂贵模型
[providers.openrouter.models.code]
model = "anthropic/claude-3.5-sonnet"
```

## 故障排除

### 模型不可用

某些模型可能在特定时段不可用，建议配置备选：

```toml
[providers.openrouter]
default_model = "anthropic/claude-3.5-sonnet"
# 如果 Claude 不可用，OpenRouter 会自动路由到可用提供商
```

### 认证失败

```bash
# 验证 API key
curl https://openrouter.ai/api/v1/auth/key \
  -H "Authorization: Bearer $OPENROUTER_API_KEY"
```

## 官方资源

- [OpenRouter 首页](https://openrouter.ai/)
- [模型列表](https://openrouter.ai/models)
- [API 文档](https://openrouter.ai/docs)
- [定价页面](https://openrouter.ai/models?tab=pricing)
