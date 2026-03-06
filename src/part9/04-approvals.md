# 审批流程配置

对于涉及生产环境变更、敏感数据访问或高成本资源消耗的操作，OpenClaw 提供了内置的审批流程机制，确保关键操作经过人工审核。

## 审批类型

### 1. 危险操作审批 (Critical Action Approval)

当代理尝试执行被标记为 `critical` 的操作时，系统会自动挂起任务并通知审批人。

**配置示例**:

```yaml
agents:
  - name: "DB-Admin-Agent"
    actions:
      - name: "drop_table"
        approval:
          required: true
          approvers: ["@sre-lead", "@tech-director"]
          notificationChannel: "slack://C12345678"
```

### 2. 二次确认 (Double Confirmation)

对于某些操作，可能不需要高级别审批，但需要操作者本人进行二次确认，以防止误操作。

```yaml
workflow:
  steps:
    - name: "restart-service"
      confirm:
        message: "您确定要重启生产环境服务吗？"
        timeout: "30s"
```

## 审批工作流集成

OpenClaw 可以与外部审批系统集成，如 Jira, GitHub PR 或自定义 Webhook。

### 集成 Slack 交互式按钮

审批人可以直接在 Slack 中点击“允许”或“拒绝”。

```yaml
approvals:
  provider: "slack"
  config:
    signingSecret: "${SLACK_SIGNING_SECRET}"
    botToken: "${SLACK_BOT_TOKEN}"
```

## 审批策略配置

可以根据条件动态决定是否需要审批：

```yaml
approvalRules:
  - condition: "action.impact == 'high' && env == 'prod'"
    required: true
    approvers: ["admin-group"]
  - condition: "action.cost > 100"
    required: true
    approvers: ["finance-team"]
```

## 最佳实践

1.  **定义清晰的审批人**：确保每个关键操作都有明确的责任人。
2.  **设置合理的超时**：避免审批流程长时间挂起导致自动化失效。
3.  **记录审批上下文**：在审批请求中包含足够的上下文信息（如：为什么执行此操作、影响范围），方便审批人决策。
4.  **紧急绕过机制**：在极端情况下（如系统故障且审批人不可用），应预留受控的紧急绕过手段，并触发高等级告警。
