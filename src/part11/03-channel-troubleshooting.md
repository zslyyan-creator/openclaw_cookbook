# 通道连接问题

本章节主要针对 WhatsApp 和 Telegram 通道的常见连接问题提供排查思路和解决方案。

## 1. WhatsApp 通道常见问题

### 1.1 扫码登录失败
- **现象**: 手机端扫描二维码后，OpenClaw 界面无响应或提示登录超时。
- **解决**:
  - 确保手机和服务器的网络环境稳定。
  - 检查服务器是否能正常访问 WhatsApp 的 Web 端域名。
  - 尝试清除浏览器缓存或更换浏览器重新扫码。

### 1.2 消息发送失败 (Status: Failed)
- **原因**: 账号被封禁、接收方号码格式错误或网络波动。
- **解决**:
  - 在手机端确认账号是否能正常发送消息。
  - 确保号码包含国家代码（如 `+86...`）。
  - 检查 WhatsApp Business API 的配额限制。

### 1.3 接收不到消息 (Webhook 问题)
- **原因**: Webhook 地址配置错误或服务器防火墙拦截。
- **解决**:
  - 验证 Webhook URL 是否可从公网访问。
  - 检查 SSL 证书是否有效。

## 2. Telegram 通道常见问题

### 2.1 Bot Token 无效
- **现象**: 启动时提示 `Unauthorized`。
- **解决**:
  - 确认从 @BotFather 获取的 Token 完整且无误。
  - 检查是否有多个实例同时使用同一个 Token。

### 2.2 无法连接到 Telegram 服务器
- **原因**: 网络环境限制（如在中国大陆境内服务器）。
- **解决**:
  - 配置 HTTP/SOCKS5 代理。
  - 在 `config.yaml` 中设置 `proxy` 参数。

### 2.3 Webhook 冲突
- **现象**: 消息接收延迟或完全收不到。
- **解决**:
  - 确认是否同时开启了 Webhook 和 Long Polling。
  - 使用 `getWebhookInfo` API 检查当前的 Webhook 状态。

## 3. 通用排查步骤

1. **检查网络连通性**: 使用 `curl` 或 `ping` 测试目标平台的 API 域名。
2. **查看通道日志**: 过滤 `channel` 关键字查看详细错误信息。
3. **测试连接**: 使用 `openclaw test channel <channel_id>` 进行连通性测试。
