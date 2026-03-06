# 成本优化策略

随着 AI 助手的广泛使用，API 费用可能会迅速增加。OpenClaw 提供了多种内置机制和最佳实践，帮助您在保持高性能的同时，最大限度地降低成本。

## 核心优化策略

### 1. 任务分级与模型匹配

并非所有任务都需要最昂贵的模型（如 Claude 3 Opus 或 GPT-4）。

*   **简单任务**：使用轻量级模型（如 Claude 3.5 Haiku, GPT-4o-mini）。
*   **复杂任务**：仅在需要深度推理或复杂代码生成时使用旗舰模型（如 Claude 3.5 Sonnet）。
*   **本地任务**：对于隐私敏感或简单的文本处理，使用 Ollama 本地模型（零成本）。

### 2. 提示词优化 (Prompt Engineering)

*   **精简提示词**：减少不必要的背景信息和冗长的指令。
*   **结构化输出**：要求模型以 JSON 或 Markdown 格式返回，减少解析错误导致的重试。
*   **Few-shot 示例**：提供少量高质量示例，通常比长篇大论的指令更有效。

### 3. 上下文管理

*   **限制上下文长度**：在 `config.toml` 中设置合理的 `max_tokens`。
*   **对话截断**：对于长对话，仅保留最近的几轮对话或进行摘要处理。
*   **避免重复发送大文件**：如果需要分析大文件，先进行预处理或分块。

## OpenClaw 成本控制配置

### 预算限制

您可以为每个提供商或全局设置预算上限：

```toml
[billing.limits]
monthly_total_budget = 100.0 # 美元
alert_threshold = 0.8 # 达到 80% 时发送告警

[billing.providers.openai]
monthly_budget = 30.0
```

### 缓存机制

OpenClaw 支持对常见的请求进行缓存，避免重复调用 API：

```toml
[runtime.cache]
enabled = true
ttl = 3600 # 缓存 1 小时
storage = "memory" # 或 "redis", "disk"
```

## 成本对比参考

| 模型级别 | 代表模型 | 估算成本 (每 1M tokens) | 适用场景 |
| :--- | :--- | :--- | :--- |
| **旗舰级** | Claude 3.5 Sonnet / GPT-4o | $3.00 - $15.00 | 核心逻辑、复杂代码 |
| **轻量级** | Claude 3.5 Haiku / GPT-4o-mini | $0.15 - $1.25 | 简单对话、分类、摘要 |
| **开源级** | Llama 3.1 / Qwen 2.5 (via OpenRouter) | $0.10 - $2.00 | 通用任务、长文本 |
| **本地级** | Ollama (Llama 3 / Qwen 2) | $0.00 | 隐私敏感、离线任务 |

## 进阶技巧：混合模型工作流

通过 OpenClaw 的 Agent 编排功能，您可以实现成本最优的工作流：

1.  **第一步**：使用 **GPT-4o-mini** (便宜) 对用户请求进行分类和初步分析。
2.  **第二步**：如果任务复杂，则调用 **Claude 3.5 Sonnet** (昂贵) 进行核心处理。
3.  **第三步**：使用 **Ollama** (免费) 对结果进行格式化或本地保存。

```toml
[[workflows.cost_optimized]]
steps = [
    { agent = "classifier", model = "gpt-4o-mini" },
    { agent = "executor", model = "claude-3-5-sonnet" },
    { agent = "formatter", model = "ollama:qwen2.5" }
]
```

## 总结

成本优化是一个持续的过程。建议定期查看 OpenClaw 的使用统计报告，识别高成本任务，并尝试使用更便宜的模型或优化提示词来降低开支。
