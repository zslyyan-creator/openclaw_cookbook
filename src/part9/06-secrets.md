# 密钥管理

在自动化流程中，安全地管理 API 密钥、数据库凭据和 SSH 密钥至关重要。OpenClaw 提供了多种机制来确保敏感信息不被泄露。

## 密钥引用机制 (SecretRef)

推荐使用 `SecretRef` 语法在配置文件中引用密钥，而不是直接写入明文。

### 1. 引用环境变量

```yaml
auth:
  token: "${OPENCLAW_API_TOKEN}"
```

### 2. 引用外部 Secret 管理器

OpenClaw 支持集成 HashiCorp Vault, AWS Secrets Manager 等。

```yaml
database:
  password:
    secretRef:
      name: "prod-db-password"
      key: "password"
      backend: "vault"
```

## 环境变量注入

在定义代理或工作流时，可以将 Secret 安全地注入到执行环境的环境变量中。

```yaml
agents:
  - name: "GitHub-Agent"
    env:
      - name: "GITHUB_TOKEN"
        valueFrom:
          secretKeyRef:
            name: "github-secrets"
            key: "api-token"
```

## 加密存储

如果使用 OpenClaw 自带的存储后端，所有标记为 `Secret` 的字段都会在数据库中加密存储。

-   **加密算法**：AES-256-GCM。
-   **密钥管理**：主加密密钥 (Master Key) 应存储在硬件安全模块 (HSM) 或环境变量中。

## 日志脱敏 (Log Masking)

OpenClaw 会自动识别并屏蔽日志输出中的敏感信息。

-   **自动脱敏**：所有通过 `SecretRef` 注入的变量值在日志中都会被替换为 `[REDACTED]`。
-   **自定义模式**：可以配置正则表达式来匹配并屏蔽特定格式的敏感数据（如信用卡号）。

```yaml
security:
  masking:
    enabled: true
    rules:
      - pattern: '(?i)password=\S+'
      - pattern: '(?i)api_key=\S+'
```

## 安全最佳实践

1.  **禁止硬编码**：严禁在 Git 仓库中提交包含明文密钥的配置文件。
2.  **最小特权密钥**：为每个代理生成独立的、权限受限的 API Token。
3.  **定期轮换**：利用外部 Secret 管理器的自动轮换功能。
4.  **审计密钥访问**：记录谁在什么时候访问了哪个 Secret。

