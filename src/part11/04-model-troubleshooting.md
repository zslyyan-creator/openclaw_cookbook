# 模型连接问题

模型连接问题通常表现为请求成功到达 Gateway，但无法正确路由到具体的 AI 模型，或者模型返回了非预期的错误。

## 1. 常见 API 错误

### 1.1 401 Unauthorized
- **原因**: API Key 无效、过期或配置错误。
- **解决**: 重新检查并更新 `config.yaml` 中的 API Key。

### 1.2 429 Too Many Requests
- **原因**: 触发了 AI 平台的频率限制（Rate Limit）。
- **解决**:
  - 增加多个通道进行负载均衡。
  - 调整请求频率或升级 AI 平台套餐。

### 1.3 500 Internal Server Error
- **原因**: AI 平台内部故障。
- **解决**: 检查 AI 平台的状态页（如 OpenAI Status），或尝试切换到备用模型。

## 2. 模型切换与路由

### 2.1 自动切换失败
- **现象**: 主模型不可用时，系统未自动切换到备用模型。
- **解决**:
  - 检查 `fallback_models` 配置。
  - 确保备用模型所在的通道处于正常状态。

### 2.2 模型映射错误
- **现象**: 请求 `gpt-4` 却返回了 `gpt-3.5` 的结果。
- **解决**:
  - 检查 `model_mapping` 配置。
  - 确认通道支持的模型列表。

## 3. 调试与验证

### 3.1 开启调试模式
在 `config.yaml` 中开启调试模式以查看完整的请求和响应 Payload：

```yaml
gateway:
  debug: true
```

### 3.2 使用测试脚本
运行内置的测试脚本验证模型连通性：

```bash
openclaw test model <model_name>
```

## 4. 响应超时设置

某些模型（如 GPT-4）响应较慢。如果 Gateway 的超时设置过短，会导致请求被提前中断。请在 `config.yaml` 中适当增加 `timeout` 值。
