# Gateway 诊断

Gateway 是 OpenClaw 的核心组件，负责消息路由和状态管理。当系统出现异常时，首先需要对 Gateway 进行诊断。

## 1. 状态检查命令

使用以下命令检查 Gateway 的运行状态：

```bash
openclaw status gateway
```

输出示例：
- **Running**: Gateway 正常运行。
- **Stopped**: Gateway 已停止。
- **Error**: Gateway 运行异常，需查看日志。

## 2. 诊断命令

OpenClaw 提供了内置的诊断工具来检查 Gateway 的健康状况：

```bash
openclaw diag gateway
```

该命令会检查：
- 配置文件完整性
- 数据库连接状态
- 消息队列积压情况
- 内存与 CPU 占用

## 3. 常见状态异常及处理

### 3.1 Gateway 无法启动
- **原因**: 端口冲突或配置文件错误。
- **解决**: 
  - 检查 `config/gateway.yaml` 中的端口设置。
  - 使用 `netstat -tuln | grep <port>` 检查端口是否被占用。

### 3.2 消息路由延迟
- **原因**: 消息队列堆积或下游通道响应慢。
- **解决**:
  - 检查 Redis 队列长度。
  - 增加 Gateway 的工作线程数。

### 3.3 数据库连接失败
- **原因**: 数据库服务未启动或凭据错误。
- **解决**:
  - 确认 PostgreSQL/MySQL 服务状态。
  - 验证 `DATABASE_URL` 环境变量。

## 4. 实时监控

你可以通过以下命令实时查看 Gateway 的处理指标：

```bash
openclaw monitor gateway --live
```

重点关注：
- **TPS (Transactions Per Second)**: 每秒处理的消息数。
- **Latency**: 消息处理的平均延迟。
- **Error Rate**: 错误率。
