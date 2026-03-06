# Gmail Pub/Sub 集成

Gmail Pub/Sub 集成允许 OpenClaw 在你的 Gmail 邮箱收到新邮件时立即获得通知，从而实现实时的邮件自动化处理。

## 什么是 Gmail Pub/Sub？

Google Cloud Pub/Sub 是一种异步消息传递服务。通过将 Gmail 与 Pub/Sub 结合，你可以订阅邮箱的变更事件，而无需频繁轮询 Gmail API。

## 配置流程

配置 Gmail Pub/Sub 集成涉及多个步骤，包括 Google Cloud 控制台设置和 OpenClaw 配置。

### 1. Google Cloud 控制台设置

1.  **创建项目**：在 Google Cloud Console 中创建一个新项目。
2.  **启用 API**：启用 Gmail API 和 Cloud Pub/Sub API。
3.  **创建 Topic**：在 Pub/Sub 中创建一个 Topic（例如 `gmail-notifications`）。
4.  **配置权限**：授予 `gmail-api-push@system.gserviceaccount.com` 发布消息到该 Topic 的权限。
5.  **创建订阅 (Subscription)**：创建一个 Pull 或 Push 订阅，以便 OpenClaw 可以接收消息。

### 2. 设置 Gmail Watch

你需要调用 Gmail API 的 `watch` 方法来启动通知。

```python
request = {
    'labelIds': ['INBOX'],
    'topicName': 'projects/your-project-id/topics/gmail-notifications'
}
service.users().watch(userId='me', body=request).execute()
```

注意：`watch` 注册通常在 7 天后过期，因此需要定期（如通过 Cron 任务）重新注册。

### 3. OpenClaw 接收器配置

在 OpenClaw 中，你需要配置一个监听器来处理来自 Pub/Sub 的消息。

```yaml
gmail_pubsub:
  project_id: "your-project-id"
  subscription_name: "your-subscription-name"
  credentials_path: "path/to/service-account.json"
```

## 邮件处理逻辑

当 OpenClaw 收到通知时，它通常会执行以下操作：

1.  **获取变更 ID**：从 Pub/Sub 消息中提取 `historyId`。
2.  **拉取邮件详情**：使用 `historyId` 调用 Gmail API 获取新邮件的内容。
3.  **解析邮件**：提取发件人、主题、正文和附件。
4.  **触发自动化**：根据邮件内容触发相应的业务流程。

## 示例：自动处理发票邮件

```python
def process_gmail_notification(message):
    email_data = fetch_latest_email(message['historyId'])
    if "invoice" in email_data['subject'].lower():
        extract_invoice_data(email_data['body'])
        save_to_accounting_system(email_data['attachments'])
```

## 优势

*   **实时性**：邮件到达后几秒内即可开始处理。
*   **效率**：避免了昂贵且低效的 API 轮询。
*   **可靠性**：Pub/Sub 确保消息至少被投递一次。

## 常见问题与注意事项

*   **配额限制**：注意 Gmail API 和 Pub/Sub 的使用配额。
*   **权限管理**：确保服务账号具有足够的权限，但遵循最小权限原则。
*   **消息幂等性**：由于 Pub/Sub 可能会多次投递同一消息，处理器必须是幂等的。
*   **Watch 过期**：务必实现自动续期逻辑。
