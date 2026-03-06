# AWS Bedrock 配置

AWS Bedrock 是亚马逊提供的一项完全托管的服务，通过统一的 API 提供来自领先 AI 公司（如 Anthropic, Meta, Mistral, Stability AI 等）的高性能基础模型。

## 为什么选择 AWS Bedrock？

*   **企业级安全**：数据不会用于训练基础模型，且符合 AWS 的安全合规标准。
*   **高可用性**：利用 AWS 的全球基础设施，提供极高的稳定性和可扩展性。
*   **统一计费**：所有模型费用都包含在您的 AWS 账单中。
*   **模型多样性**：支持 Claude 3.5, Llama 3.1, Mistral Large 等顶级模型。

## 准备工作

### 1. 启用模型访问

在 AWS 控制台中，进入 **Amazon Bedrock > Model access**，手动启用您想要使用的模型（例如 Anthropic Claude 3.5 Sonnet）。

### 2. 配置 AWS 凭证

您需要具有 Bedrock 访问权限的 AWS IAM 用户或角色。

#### 环境变量方式（推荐）

```bash
export AWS_ACCESS_KEY_ID="your_access_key"
export AWS_SECRET_ACCESS_KEY="your_secret_key"
export AWS_REGION="us-east-1"
```

#### AWS 配置文件方式

在 `~/.aws/credentials` 中：
```ini
[default]
aws_access_key_id = your_access_key
aws_secret_access_key = your_secret_key
```

## OpenClaw 配置

### 基础配置

在 `config.toml` 中添加 Bedrock 提供商配置：

```toml
[providers.bedrock]
region = "us-east-1"
default_model = "anthropic.claude-3-5-sonnet-20241022-v2:0"
```

### 完整配置示例

```toml
[providers.bedrock]
# AWS 区域
region = "us-east-1"

# 默认模型 ID
default_model = "anthropic.claude-3-5-sonnet-20241022-v2:0"

# 认证（如果未通过环境变量或 AWS 配置文件设置）
# access_key = "${AWS_ACCESS_KEY_ID}"
# secret_key = "${AWS_SECRET_ACCESS_KEY}"

# 生成参数
max_tokens = 4096
temperature = 0.7

# 超时设置
[providers.bedrock.timeout]
connect = 30
read = 300
```

## 常用模型 ID

| 模型名称 | Bedrock 模型 ID |
| :--- | :--- |
| **Claude 3.5 Sonnet** | `anthropic.claude-3-5-sonnet-20241022-v2:0` |
| **Claude 3.5 Haiku** | `anthropic.claude-3-5-haiku-20241022-v1:0` |
| **Llama 3.1 70B** | `meta.llama3-1-70b-instruct-v1:0` |
| **Mistral Large 2** | `mistral.mistral-large-2407-v1:0` |

## 在 Agent 中使用 Bedrock

```toml
[[agents]]
name = "enterprise-assistant"
provider = "bedrock"
model = "anthropic.claude-3-5-sonnet-20241022-v2:0"
system_prompt = "你是一个企业级 AI 助手，运行在 AWS Bedrock 之上。"
```

## 故障排除

### AccessDeniedException

*   确保 IAM 用户具有 `AmazonBedrockFullAccess` 权限。
*   检查是否在 AWS 控制台中启用了该模型的访问权限。

### ValidationException

*   检查模型 ID 是否正确。
*   确保所选区域（Region）支持该模型。

### 速率限制 (ThrottlingException)

*   AWS Bedrock 对每个账户和模型都有默认的配额限制。
*   如果遇到限流，可以在 AWS Service Quotas 中申请提高配额。
