# 通道访问控制

通道访问控制 (Channel Access Control) 决定了哪些外部平台（如 Slack, Discord, Webhook）可以与 OpenClaw 交互，以及它们拥有的权限范围。

## allowFrom 配置

`allowFrom` 是 OpenClaw 中用于限制请求来源的核心配置项。它可以应用于全局、特定代理或特定工作流。

### 1. IP 白名单限制

通过限制来源 IP 地址，可以有效防止未经授权的网络访问。

```yaml
transport:
  http:
    allowFrom:
      - "10.0.0.0/8"      # 仅允许内网访问
      - "192.168.1.100"   # 允许特定跳板机访问
```

### 2. 通道标识符限制

限制只有特定的 Slack 频道或 Discord 服务器可以触发指令。

```yaml
channels:
  slack:
    enabled: true
    allowFrom:
      - "C12345678" # 仅允许 #ops-prod 频道
      - "C87654321" # 仅允许 #alerts 频道
```

## 访问控制策略 (ACL)

除了来源限制，还可以定义更细粒度的访问策略。

### 1. 指令白名单

在特定通道中仅允许执行特定的指令。

```yaml
accessControl:
  - channelId: "C12345678"
    allowCommands: ["/status", "/deploy"]
    denyCommands: ["/delete", "/reset"]
```

### 2. 用户白名单

限制只有特定的用户 ID 可以触发敏感操作。

```yaml
accessControl:
  - channelId: "C12345678"
    allowUsers: ["U12345", "U67890"]
```

## Webhook 安全

对于通过 Webhook 触发的自动化，OpenClaw 提供了额外的安全层：

-   **签名验证**：验证 Webhook 请求头中的 HMAC 签名，确保请求未被篡改。
-   **Secret 校验**：每个 Webhook 对应一个唯一的 Secret。

```yaml
webhooks:
  - id: "github-push"
    secret: "${GITHUB_WEBHOOK_SECRET}"
    allowFrom: ["140.82.112.0/20"] # GitHub Webhook IP 范围
```

## 安全最佳实践

1.  **默认拒绝 (Default Deny)**：如果没有明确允许，则拒绝所有访问。
2.  **最小化暴露面**：仅开放必要的通道 and 指令。
3.  **结合身份验证**：通道访问控制应与用户身份验证配合使用，实现双重校验。
4.  **定期审计**：检查 `allowFrom` 列表，移除过时的 IP 或频道 ID。
