# 模型提供商概述

OpenClaw 支持多种模型提供商，让你能够灵活选择最适合需求的 AI 模型。本章节将详细介绍每个提供商的配置方法和最佳实践。

## 支持的提供商

| 提供商 | 类型 | 主要模型 | 特点 |
|--------|------|----------|------|
| Anthropic Claude | 商业 API | Claude 3.5/3.0 系列 | 推理能力强，代码生成优秀 |
| OpenAI GPT | 商业 API | GPT-4o, GPT-4, GPT-3.5 | 功能全面，生态系统成熟 |
| OpenRouter | 聚合平台 | 100+ 模型 | 统一接口，灵活切换 |
| Ollama | 本地部署 | Llama, Mistral, Qwen 等 | 隐私安全，无网络依赖 |
| AWS Bedrock | 云服务 | Claude, Llama, Titan 等 | 企业级，与其他 AWS 服务集成 |
| 国产模型 | 国内 API | Qwen, Moonshot, ERNIE 等 | 中文优化，国内访问稳定 |

## 选择指南

### 按使用场景选择

**代码开发助手**
- 首选: Claude 3.5 Sonnet (代码理解和生成能力最强)
- 备选: GPT-4o, GPT-4

**日常对话和通用任务**
- 首选: GPT-4o (速度快，功能全面)
- 备选: Claude 3.5 Haiku (性价比高)

**隐私敏感场景**
- 首选: Ollama 本地模型 (数据不出本地)
- 备选: AWS Bedrock (企业级合规)

**中文内容处理**
- 首选: Qwen 2.5, Moonshot
- 备选: 文心一言, 智谱清言

**预算受限**
- 首选: Ollama + 开源模型 (免费)
- 备选: GPT-3.5-turbo, Claude 3 Haiku

### 按预算选择

| 预算级别 | 推荐方案 | 月估算成本 |
|----------|----------|------------|
| 免费 | Ollama 本地运行 | $0 |
| 低 ($10-30) | Claude Haiku / GPT-3.5 | ~$15 |
| 中 ($30-100) | Claude Sonnet / GPT-4o | ~$50 |
| 高 ($100+) | GPT-4 / Claude Opus | $100+ |

## 配置结构

OpenClaw 使用统一的配置格式管理不同提供商：

```toml
[providers]

[providers.anthropic]
api_key = "sk-ant-..."
default_model = "claude-3-5-sonnet-20241022"

[providers.openai]
api_key = "sk-..."
default_model = "gpt-4o"

[providers.ollama]
base_url = "http://localhost:11434"
default_model = "llama3.2"
```

## 环境变量

所有 API 密钥都支持通过环境变量配置，避免将敏感信息写入配置文件：

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export OPENROUTER_API_KEY="sk-or-..."
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
```

在配置文件中引用环境变量：

```toml
[providers.anthropic]
api_key = "${ANTHROPIC_API_KEY}"
```

## 下一步

接下来几节将详细介绍每个提供商的具体配置方法：

1. [Anthropic Claude 配置](02-anthropic.md)
2. [OpenAI GPT 配置](03-openai.md)
3. [OpenRouter 配置](04-openrouter.md)
4. [Ollama 本地模型配置](05-ollama.md)
5. [AWS Bedrock 配置](06-bedrock.md)
6. [模型切换与故障转移](07-model-failover.md)
7. [成本优化策略](08-cost-optimization.md)
8. [国产模型配置](09-chinese-models.md)
