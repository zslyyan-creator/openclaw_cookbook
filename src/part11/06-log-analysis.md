# 日志分析

日志是排查 OpenClaw 问题的最直接手段。通过分析日志，可以快速定位请求失败的原因。

## 1. 日志文件位置

默认情况下，OpenClaw 的日志存储在 `logs/` 目录下：

- `gateway.log`: Gateway 的运行日志。
- `access.log`: HTTP 请求访问日志。
- `error.log`: 错误日志。

## 2. 日志格式解读

典型的日志条目如下：

```text
2023-10-27 10:00:00 [INFO] Request received: user_id=123, model=gpt-4, channel=openai-1
2023-10-27 10:00:05 [ERROR] Channel error: channel=openai-1, error="Rate limit exceeded"
```

- **时间戳**: 事件发生的时间。
- **日志级别**: `INFO`, `WARN`, `ERROR`, `DEBUG`。
- **关键信息**: 用户 ID、模型名称、通道名称、错误详情。

## 3. 常用日志查询命令

- **实时查看日志**:
  ```bash
  tail -f logs/gateway.log
  ```
- **搜索特定错误**:
  ```bash
  grep "ERROR" logs/gateway.log
  ```
- **统计请求频率**:
  ```bash
  awk '{print $4}' logs/access.log | sort | uniq -c | sort -nr
  ```

## 4. 结构化日志 (JSON)

如果配置了结构化日志，可以使用 `jq` 工具进行更复杂的查询：

```bash
cat logs/gateway.json | jq 'select(.level == "ERROR") | {time, message, user_id}'
```

## 5. 集中式日志管理

对于大规模部署，建议将日志发送到 ELK (Elasticsearch, Logstash, Kibana) 或 Loki 等集中式日志管理系统，以便进行可视化分析和告警配置。
