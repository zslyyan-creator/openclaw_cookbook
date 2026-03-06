# Ollama 本地模型配置

Ollama 是一个强大的工具，允许您在本地运行开源大语言模型（LLM）。通过 OpenClaw 与 Ollama 的集成，您可以实现完全私有、无 API 费用的 AI 助手。

## 为什么选择 Ollama？

*   **隐私安全**：数据完全在本地处理，不上传到云端。
*   **零成本**：无需支付 API 费用，仅消耗本地计算资源。
*   **离线使用**：在没有网络连接的情况下也能正常工作。
*   **模型丰富**：支持 Llama 3, Qwen 2, Mistral, Gemma 等众多优秀开源模型。

## 安装与启动

### 1. 安装 Ollama

访问 [ollama.com](https://ollama.com/) 下载并安装适用于您操作系统的版本（macOS, Linux, Windows）。

### 2. 启动服务

安装完成后，Ollama 默认会在后台运行。您可以通过命令行验证：

```bash
ollama --version
```

### 3. 下载模型

在终端中运行以下命令下载您想要使用的模型：

```bash
ollama pull llama3.2
ollama pull qwen2.5:7b
```

## OpenClaw 配置

### 基础配置

在 `config.toml` 中添加 Ollama 提供商配置：

```toml
[providers.ollama]
base_url = "http://localhost:11434"
default_model = "llama3.2"
```

### 完整配置示例

```toml
[providers.ollama]
# Ollama 服务地址，默认为 localhost:11434
base_url = "http://localhost:11434"

# 默认使用的模型
default_model = "llama3.2"

# 生成参数
max_tokens = 4096
temperature = 0.7
top_p = 0.9

# 超时设置（本地模型推理可能较慢，建议设置较长的超时）
[providers.ollama.timeout]
connect = 10
read = 600
write = 10

# 速率限制（本地模型受限于硬件，通常不需要严格限制，但可以防止过载）
[providers.ollama.rate_limit]
requests_per_minute = 10
```

## 在 Agent 中使用本地模型

您可以为特定的 Agent 指定使用 Ollama：

```toml
[[agents]]
name = "local-assistant"
provider = "ollama"
model = "qwen2.5:7b"
system_prompt = "你是一个运行在本地的 AI 助手，擅长保护用户隐私。"
```

## 高级技巧

### 1. 运行视觉模型

Ollama 支持 LLaVA 等视觉模型。在 OpenClaw 中配置：

```toml
[providers.ollama.models.vision]
model = "llava"
enable_vision = true
```

### 2. 自定义 Modelfile

您可以创建自定义的 Ollama 模型来调整系统提示词或参数：

1. 创建一个名为 `Modelfile` 的文件：
   ```dockerfile
   FROM llama3.2
   PARAMETER temperature 0.5
   SYSTEM """
   You are a specialized coding assistant.
   """
   ```
2. 创建模型：`ollama create my-coder -f Modelfile`
3. 在 OpenClaw 中引用：`model = "my-coder"`

### 3. 硬件加速

*   **NVIDIA GPU**: Ollama 自动支持 CUDA。
*   **Apple Silicon**: 自动支持 Metal 加速。
*   **CPU**: 如果没有 GPU，Ollama 会使用 CPU 推理，但速度较慢。

## 常见问题排查

### 无法连接到 Ollama

*   确保 Ollama 进程正在运行。
*   检查 `base_url` 是否正确。
*   如果在 Docker 中运行 OpenClaw，请使用 `http://host.docker.internal:11434`。

### 推理速度过慢

*   检查模型大小是否超过显存/内存容量。
*   尝试使用更小的量化版本（例如 `qwen2.5:0.5b` 或 `llama3.2:1b`）。
*   关闭其他占用大量资源的程序。

### 模型未找到

*   确保已执行 `ollama pull <model_name>`。
*   检查模型名称拼写是否与 `ollama list` 中的一致。
