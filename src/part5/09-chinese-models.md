# 国产模型配置（Qwen/Moonshot等）

国产大语言模型（LLM）在中文理解、本土文化适应性以及长文本处理方面表现出色。OpenClaw 支持通过 OpenAI 兼容接口或原生 API 轻松集成这些模型。

## 为什么选择国产模型？

*   **中文优化**：对中文语境、成语、俚语和文化背景有更深的理解。
*   **长文本能力**：如 Moonshot (Kimi) 支持极长的上下文窗口（128K - 2M）。
*   **访问稳定**：国内访问速度快，无需特殊网络环境。
*   **性价比高**：通常比同级别的国际模型更便宜，甚至有大量免费额度。

## 常用国产模型提供商

### 1. 阿里通义千问 (Qwen)

*   **特点**：开源生态极佳，Qwen 2.5 在代码和数学方面表现强劲。
*   **API Key 获取**：[阿里云百炼平台](https://bailian.console.aliyun.com/)
*   **配置示例**：
    ```toml
    [providers.qwen]
    api_key = "sk-..."
    base_url = "https://dashscope.aliyuncs.com/compatible-mode/v1"
    default_model = "qwen-plus"
    ```

### 2. 月之暗面 (Moonshot/Kimi)

*   **特点**：擅长超长文本分析和复杂对话。
*   **API Key 获取**：[Moonshot 开放平台](https://platform.moonshot.cn/)
*   **配置示例**：
    ```toml
    [providers.moonshot]
    api_key = "sk-..."
    base_url = "https://api.moonshot.cn/v1"
    default_model = "moonshot-v1-32k"
    ```

### 3. 深度求索 (DeepSeek)

*   **特点**：极高性价比，DeepSeek-V2 在推理和代码方面非常出色。
*   **API Key 获取**：[DeepSeek 开放平台](https://platform.deepseek.com/)
*   **配置示例**：
    ```toml
    [providers.deepseek]
    api_key = "sk-..."
    base_url = "https://api.deepseek.com"
    default_model = "deepseek-chat"
    ```

### 4. 智谱 AI (GLM)

*   **特点**：清华系背景，GLM-4 性能全面，支持多模态。
*   **API Key 获取**：[智谱 AI 开放平台](https://open.bigmodel.cn/)
*   **配置示例**：
    ```toml
    [providers.zhipu]
    api_key = "your_api_key"
    base_url = "https://open.bigmodel.cn/api/paas/v4/"
    default_model = "glm-4"
    ```

## 统一配置示例

在 `config.toml` 中，您可以同时配置多个国产模型：

```toml
[providers]

[providers.qwen]
api_key = "${QWEN_API_KEY}"
base_url = "https://dashscope.aliyuncs.com/compatible-mode/v1"
default_model = "qwen-max"

[providers.moonshot]
api_key = "${MOONSHOT_API_KEY}"
base_url = "https://api.moonshot.cn/v1"
default_model = "moonshot-v1-128k"

[providers.deepseek]
api_key = "${DEEPSEEK_API_KEY}"
base_url = "https://api.deepseek.com"
default_model = "deepseek-coder"
```

## 在 Agent 中使用

```toml
[[agents]]
name = "chinese-expert"
provider = "qwen"
model = "qwen-max"
system_prompt = "你是一个精通中国文化和中文写作的专家。"

[[agents]]
name = "long-doc-analyzer"
provider = "moonshot"
model = "moonshot-v1-128k"
system_prompt = "你擅长分析长篇文档并提取核心要点。"
```

## 最佳实践

1.  **使用 OpenAI 兼容接口**：大多数国产模型都提供 OpenAI 兼容的 API 接口，这使得在 OpenClaw 中配置非常简单。
2.  **环境变量管理**：强烈建议将 API Key 存储在环境变量中，避免泄露。
3.  **关注模型更新**：国产模型迭代速度极快，建议定期检查并更新到最新版本（如从 Qwen 2 升级到 Qwen 2.5）。
4.  **多模型互补**：利用 DeepSeek 进行代码编写，利用 Moonshot 处理长文档，利用 Qwen 进行通用对话。

## 故障排除

*   **401 Unauthorized**：检查 API Key 是否正确，以及账户是否有余额。
*   **429 Rate Limit**：国产模型通常有免费额度，但并发限制较低。如果遇到限流，请考虑升级套餐或增加重试机制。
*   **Base URL 错误**：确保 `base_url` 包含 `/v1` 或提供商要求的特定路径。
