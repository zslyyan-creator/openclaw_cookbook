# Webhook 集成

Webhook 是一种基于 HTTP 的回调机制，允许外部系统在特定事件发生时向 OpenClaw 发送实时通知。

## 什么是 Webhook？

与轮询（Polling）不同，Webhook 是被动接收的。当外部系统（如 GitHub, Stripe, 或自定义应用）发生事件时，它会向你预先定义的 URL 发送一个 HTTP POST 请求。

## 在 OpenClaw 中使用 Webhook

OpenClaw 提供了一个灵活的 Webhook 接收器，可以处理各种格式的 Payload。

### 配置步骤

1.  **定义端点**：在 OpenClaw 中创建一个唯一的 Webhook URL。
2.  **配置外部系统**：将该 URL 填入外部系统的 Webhook 配置项中。
3.  **编写处理器**：在 OpenClaw 中编写逻辑来解析和处理接收到的数据。

### 示例处理器 (Python)

```python
from openclaw import WebhookHandler

class MyWebhookHandler(WebhookHandler):
    def handle(self, payload):
        event_type = payload.get('event')
        if event_type == 'order_created':
            self.process_order(payload['data'])
        return {"status": "success"}
```

## 安全性考虑

由于 Webhook 端点是公开的，安全性至关重要：

*   **签名验证**：验证请求头中的签名（如 `X-Hub-Signature`），确保请求来自可信源。
*   **IP 白名单**：仅允许来自特定 IP 地址范围的请求。
*   **HTTPS**：始终使用加密的 HTTPS 连接。
*   **幂等性**：确保多次接收到相同的 Webhook 请求不会导致副作用。

## 常见集成场景

*   **支付通知**：接收 Stripe 或 PayPal 的支付成功回调。
*   **代码托管**：接收 GitHub 或 GitLab 的 Push 或 PR 事件。
*   **消息推送**：接收来自 Slack 或 Discord 的交互式消息。
*   **物联网 (IoT)**：接收传感器上报的数据。
