# Anthropic Claude 配置

Anthropic 的 Claude 系列模型以出色的推理能力和代码生成质量著称，是开发者首选的 AI 助手之一。

## 获取 API Key

1. 访问 [Anthropic Console](https://console.anthropic.com/)
2. 注册或登录账号
3. 进入 Settings > API Keys
4. 点击 "Create Key" 生成新密钥
5. 复制密钥并妥善保存（仅显示一次）

## 可用模型

| 模型 | 上下文长度 | 特点 | 适用场景 |
|------|-----------|------|----------|
| claude-3-5-sonnet-20241022 | 200K | 最佳性价比，代码能力强 | 日常开发，复杂推理 |
| claude-3-5-haiku-20241022 | 200K | 最快响应，成本低 | 简单任务，实时对话 |
| claude-3-opus-20240229 | 200K | 最强推理，最高质量 | 高难度任务，研究分析 |
| claude-3-sonnet-20240229 | 200K | 平衡性能 | 通用任务 |
| claude-3-haiku-20240307 | 200K | 超快响应 | 简单问答 |

## 基础配置

### TOML 配置

```toml
[providers.anthropic]
api_key = "sk-ant-api03-..."
default_model = "claude-3-5-sonnet-20241022"
max_tokens = 4096
temperature = 0.7

[providers.anthropic.rate_limit]
requests_per_minute = 50
tokens_per_minute = 40000
```

### 环境变量方式

```bash
export ANTHROPIC_API_KEY="sk-ant-api03-..."
```

配置文件中使用变量引用：

```toml
[providers.anthropic]
api_key = "${ANTHROPIC_API_KEY}"
default_model = "claude-3-5-sonnet-20241022"
```

## 完整配置示例

```toml
[providers.anthropic]
# 认证
api_key = "${ANTHROPIC_API_KEY}"

# 默认模型设置
default_model = "claude-3-5-sonnet-20241022"

# 生成参数
max_tokens = 4096
temperature = 0.7
top_p = 0.9
top_k = 40

# 重试配置
[providers.anthropic.retry]
max_retries = 3
base_delay = 1.0
max_delay = 60.0

# 速率限制
[providers.anthropic.rate_limit]
requests_per_minute = 50
tokens_per_minute = 40000

# 超时设置
[providers.anthropic.timeout]
connect = 30
read = 300
write = 30
```

## 按任务配置不同模型

```toml
[providers.anthropic.models.code]
model = "claude-3-5-sonnet-20241022"
max_tokens = 8192
temperature = 0.2
system_prompt = "You are an expert programmer. Provide clean, well-documented code."

[providers.anthropic.models.chat]
model = "claude-3-5-haiku-20241022"
max_tokens = 2048
temperature = 0.8

[providers.anthropic.models.analysis]
model = "claude-3-opus-20240229"
max_tokens = 4096
temperature = 0.3
```

## 在 Agent 中使用

```toml
[[agents]]
name = "code-assistant"
provider = "anthropic"
model = "claude-3-5-sonnet-20241022"
system_prompt = "You are a helpful coding assistant."

[[agents]]
name = "quick-chat"
provider = "anthropic"
model = "claude-3-5-haiku-20241022"
```

## 成本参考

| 模型 | 输入 ($/M tokens) | 输出 ($/M tokens) |
|------|-------------------|-------------------|
| Claude 3.5 Sonnet | $3.00 | $15.00 |
| Claude 3.5 Haiku | $0.25 | $1.25 |
| Claude 3 Opus | $15.00 | $75.00 |
| Claude 3 Sonnet | $3.00 | $15.00 |
| Claude 3 Haiku | $0.25 | $1.25 |

## 使用技巧

### 系统提示词优化

Claude 对系统提示词响应良好，建议在配置中设置清晰的角色定义：

```toml
[agents.code-helper]
provider = "anthropic"
model = "claude-3-5-sonnet-20241022"
system_prompt = """
You are an expert software engineer with deep knowledge of:
- Python, Rust, TypeScript
- System design and architecture
- Code review and optimization

When writing code:
1. Follow language-specific best practices
2. Include error handling
3. Add docstrings and comments
4. Consider edge cases
"""
```

### 温度参数调整

- **coding tasks**: 0.0 - 0.3 (确定性输出)
- **creative writing**: 0.7 - 1.0 (多样性输出)
- **analysis**: 0.2 - 0.5 (平衡)

### 上下文窗口管理

Claude 支持 200K 上下文，可以发送大量代码或文档：

```python
# 读取整个代码库进行分析
with open('large_file.py', 'r') as f:
    code = f.read()

response = client.messages.create(
    model="claude-3-5-sonnet-20241022",
    max_tokens=4096,
    messages=[{
        "role": "user",
        "content": f"分析这段代码：\n\n{code}"
    }]
)
```

## 故障排除

### 常见错误

**401 Unauthorized**
- 检查 API key 是否正确
- 确认账户有余额

**429 Rate Limit**
- 降低请求频率
- 申请提高限额

**529 Overloaded**
- 暂时切换其他模型
- 稍后重试

### 调试日志

```toml
[logging]
level = "debug"
provider_logs = true
```

## 官方资源

- [Anthropic API 文档](https://docs.anthropic.com/)
- [模型对比](https://docs.anthropic.com/claude/docs/models-overview)
- [定价页面](https://www.anthropic.com/pricing)
