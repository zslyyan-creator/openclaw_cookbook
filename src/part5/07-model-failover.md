# 模型切换与故障转移

在生产环境中，依赖单一模型提供商存在风险。API 可能会遇到停机、限流或响应缓慢。OpenClaw 提供了强大的模型切换与故障转移（Failover）机制，确保您的 AI 服务始终可用。

## 故障转移的基本原理

故障转移是指当主模型（Primary Model）调用失败时，系统自动尝试使用备选模型（Fallback Model）来完成任务。

## 配置故障转移

在 OpenClaw 中，您可以在全局或特定 Agent 级别配置故障转移策略。

### 全局故障转移配置

```toml
[runtime.failover]
enabled = true
# 触发故障转移的错误类型
retry_on = ["rate_limit", "server_error", "timeout"]
# 最大重试次数
max_retries = 3

# 全局备选模型列表
fallbacks = [
    { provider = "anthropic", model = "claude-3-5-sonnet-20241022" },
    { provider = "openai", model = "gpt-4o" },
    { provider = "openrouter", model = "meta-llama/llama-3.1-70b" }
]
```

### Agent 级别的故障转移

您可以为不同的 Agent 定制不同的备选方案：

```toml
[[agents]]
name = "critical-task-agent"
provider = "anthropic"
model = "claude-3-opus-20240229"

[agents.failover]
enabled = true
fallbacks = [
    { provider = "openai", model = "gpt-4o" },
    { provider = "bedrock", model = "anthropic.claude-3-5-sonnet-20241022-v2:0" }
]
```

## 智能模型切换策略

除了被动的故障转移，OpenClaw 还支持根据任务特性主动切换模型。

### 1. 基于任务复杂度的切换

```toml
[strategies.complexity_routing]
# 简单任务使用轻量级模型
low_complexity = { provider = "openai", model = "gpt-4o-mini" }
# 复杂任务使用旗舰模型
high_complexity = { provider = "anthropic", model = "claude-3-5-sonnet-20241022" }
```

### 2. 基于成本的切换

在预算接近上限时，自动切换到更便宜的模型：

```toml
[strategies.cost_control]
monthly_budget = 50.0 # 美元
budget_exceeded_fallback = { provider = "ollama", model = "llama3.2" }
```

## 最佳实践

1.  **跨提供商备份**：不要只在同一个提供商的不同模型间切换（例如从 GPT-4 切换到 GPT-3.5），因为整个提供商的服务可能会同时宕机。建议跨提供商配置（例如 Anthropic -> OpenAI）。
2.  **本地模型作为最终防线**：将 Ollama 配置为最后的备选方案，这样即使所有云端服务都不可用，系统仍能提供基础功能。
3.  **监控与告警**：配置日志记录故障转移事件，以便您了解主服务的不稳定情况。
4.  **保持提示词兼容性**：确保您的系统提示词在不同模型间都能产生预期的效果。

## 示例场景

**场景：代码生成助手**

*   **主模型**：Claude 3.5 Sonnet (Anthropic) - 性能最强。
*   **第一备选**：GPT-4o (OpenAI) - 性能接近，稳定性高。
*   **第二备选**：DeepSeek-V2 (OpenRouter) - 性价比极高。
*   **最终防线**：Qwen 2.5 72B (Ollama) - 本地运行，确保可用。
