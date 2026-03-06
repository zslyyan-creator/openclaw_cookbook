# OpenAI GPT 配置

OpenAI 的 GPT 系列是最早的大规模语言模型之一，拥有成熟的生态系统和广泛的第三方工具支持。

## 获取 API Key

1. 访问 [OpenAI Platform](https://platform.openai.com/)
2. 注册或登录账号
3. 进入 API Keys 页面
4. 点击 "Create new secret key"
5. 复制密钥（仅显示一次）

注意：需要绑定支付方式才能使用 API。

## 可用模型

| 模型 | 上下文长度 | 特点 | 适用场景 |
|------|-----------|------|----------|
| gpt-4o | 128K | 最新旗舰，多模态 | 通用任务，图像理解 |
| gpt-4o-mini | 128K | 小型快速，低成本 | 简单任务，高频调用 |
| gpt-4-turbo | 128K | 长上下文，知识新 | 文档分析，知识问答 |
| gpt-4 | 8K | 经典版本，稳定 | 生产环境 |
| gpt-3.5-turbo | 16K | 快速经济 | 简单对话，原型开发 |

## 基础配置

### TOML 配置

```toml
[providers.openai]
api_key = "sk-..."
default_model = "gpt-4o"
max_tokens = 4096
temperature = 0.7
```

### 环境变量方式

```bash
export OPENAI_API_KEY="sk-..."
```

配置文件：

```toml
[providers.openai]
api_key = "${OPENAI_API_KEY}"
default_model = "gpt-4o"
```

## 完整配置示例

```toml
[providers.openai]
# 认证
api_key = "${OPENAI_API_KEY}"
organization = "org-..."  # 可选：多成员组织

# 默认模型
default_model = "gpt-4o"

# 生成参数
max_tokens = 4096
temperature = 0.7
top_p = 1.0
frequency_penalty = 0.0
presence_penalty = 0.0

# 重试配置
[providers.openai.retry]
max_retries = 3
base_delay = 1.0

# 速率限制
[providers.openai.rate_limit]
requests_per_minute = 60
tokens_per_minute = 60000

# 超时设置
[providers.openai.timeout]
connect = 30
read = 300
```

## 高级功能配置

### 函数调用 (Function Calling)

```toml
[providers.openai]
api_key = "${OPENAI_API_KEY}"
default_model = "gpt-4o"
enable_function_calling = true

[[providers.openai.functions]]
name = "get_weather"
description = "获取指定城市的天气"
parameters = '''
{
  "type": "object",
  "properties": {
    "city": {
      "type": "string",
      "description": "城市名称"
    }
  },
  "required": ["city"]
}
'''
```

### JSON 模式输出

```toml
[providers.openai]
api_key = "${OPENAI_API_KEY}"
default_model = "gpt-4o"
response_format = "json_object"
```

使用示例：

```python
response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": "列出3种编程语言及其特点，以JSON格式返回"
    }],
    response_format={"type": "json_object"}
)
```

### 视觉功能 (GPT-4o)

```toml
[agents.vision]
provider = "openai"
model = "gpt-4o"
enable_vision = true
max_image_size = "20MB"
```

```python
import base64

# 读取图片
with open("image.png", "rb") as f:
    image_data = base64.b64encode(f.read()).decode()

response = client.chat.completions.create(
    model="gpt-4o",
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "描述这张图片"},
            {
                "type": "image_url",
                "image_url": {
                    "url": f"data:image/png;base64,{image_data}"
                }
            }
        ]
    }]
)
```

## 按任务配置

```toml
# 代码生成
[providers.openai.models.code]
model = "gpt-4o"
temperature = 0.2
max_tokens = 4096

# 创意写作
[providers.openai.models.creative]
model = "gpt-4o"
temperature = 0.9
max_tokens = 2048

# 快速问答
[providers.openai.models.quick]
model = "gpt-3.5-turbo"
temperature = 0.5
max_tokens = 1024

# 数据分析
[providers.openai.models.analysis]
model = "gpt-4-turbo"
temperature = 0.3
max_tokens = 8192
```

## 在 Agent 中使用

```toml
[[agents]]
name = "general-assistant"
provider = "openai"
model = "gpt-4o"
system_prompt = "You are a helpful assistant."

[[agents]]
name = "code-reviewer"
provider = "openai"
model = "gpt-4o"
system_prompt = """
You are a code reviewer. Analyze code for:
- Bugs and errors
- Performance issues
- Security vulnerabilities
- Code style violations

Provide specific, actionable feedback.
"""

[[agents]]
name = "fast-helper"
provider = "openai"
model = "gpt-3.5-turbo"
system_prompt = "Provide quick, concise answers."
```

## 成本参考

| 模型 | 输入 ($/M tokens) | 输出 ($/M tokens) |
|------|-------------------|-------------------|
| GPT-4o | $5.00 | $15.00 |
| GPT-4o-mini | $0.15 | $0.60 |
| GPT-4 Turbo | $10.00 | $30.00 |
| GPT-4 | $30.00 | $60.00 |
| GPT-3.5 Turbo | $0.50 | $1.50 |

## 速率限制

| 等级 | 请求/分钟 | 令牌/分钟 |
|------|-----------|-----------|
| Free | 3 | 150 |
| Tier 1 | 60 | 60,000 |
| Tier 2 | 100 | 100,000 |
| Tier 3 | 1,000 | 500,000 |
| Tier 4 | 2,000 | 1,000,000 |

## 使用技巧

### 提示词工程

OpenAI 模型对结构化提示词响应良好：

```toml
[agents.structured]
provider = "openai"
model = "gpt-4o"
system_prompt = """
You are an expert assistant. Follow this format for your responses:

## Analysis
Brief analysis of the request

## Solution
Detailed solution with steps

## Example
Concrete example if applicable

## Notes
Additional considerations
"""
```

### 控制输出长度

```toml
# 简短回答
[providers.openai.models.concise]
model = "gpt-3.5-turbo"
max_tokens = 500
temperature = 0.3

# 详细回答
[providers.openai.models.detailed]
model = "gpt-4o"
max_tokens = 4096
temperature = 0.7
```

### 批处理优化

对于大量相似请求，使用批处理 API：

```python
# 批量请求
requests = [
    {"custom_id": "req-001", "method": "POST", "url": "/v1/chat/completions", "body": {...}},
    {"custom_id": "req-002", "method": "POST", "url": "/v1/chat/completions", "body": {...}},
]

batch = client.batches.create(
    input_file_id=file_id,
    endpoint="/v1/chat/completions",
    completion_window="24h"
)
```

## 故障排除

### 常见问题

**insufficient_quota**
- 检查账户余额
- 确认未超过速率限制

**context_length_exceeded**
- 减少输入文本长度
- 使用更大上下文模型

**invalid_api_key**
- 验证 API key 格式
- 检查 key 是否被撤销

### 调试配置

```toml
[logging]
level = "debug"
log_requests = true
log_responses = true
```

## 官方资源

- [OpenAI API 文档](https://platform.openai.com/docs)
- [模型概述](https://platform.openai.com/docs/models)
- [API 参考](https://platform.openai.com/docs/api-reference)
- [定价页面](https://openai.com/pricing)
