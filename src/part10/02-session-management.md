# 会话管理 (Session Management)

会话管理是 OpenClaw 维持上下文和跨时间跟踪任务进度的核心机制。通过有效的会话管理，可以实现长对话的连贯性和任务的持久化。

## 会话生命周期

1.  **创建 (Creation)**: 每次新任务开始时，系统会自动分配一个唯一的 `session_id`。
2.  **持久化 (Persistence)**: 所有的消息、工具调用和结果都会实时保存到后端数据库（如 SQLite 或 PostgreSQL）。
3.  **恢复 (Resumption)**: 用户可以通过 `session_id` 重新加载之前的上下文，继续未完成的任务。
4.  **归档 (Archiving)**: 完成的任务可以被归档，以减少活跃会话列表的负担。

## 会话持久化配置

在 OpenClaw 中，您可以配置会话的存储方式。

```yaml
# config.yaml
storage:
  type: "database"
  connection_string: "sqlite:///sessions.db"
  retention_days: 30 # 自动清理 30 天前的会话
```

## 会话管理工具

OpenClaw 提供了一系列工具来管理会话：

*   `session_list`: 列出所有可用的会话，支持按日期、Agent 类型过滤。
*   `session_read`: 读取特定会话的消息历史，支持分页。
*   `session_info`: 获取会话的元数据（如 Token 消耗、持续时间）。
*   `session_search`: 在海量会话历史中进行全文搜索。

## 实现示例：跨会话任务恢复

```python
from openclaw import OpenClaw

# 1. 启动一个新会话
app = OpenClaw()
session_id = app.start_session()
app.chat("开始一个长期的研究任务：量子计算。", session_id=session_id)

# 2. 稍后恢复该会话
app_resumed = OpenClaw()
history = app_resumed.get_session_history(session_id)
print(f"恢复会话 {session_id}，历史消息数：{len(history)}")
app_resumed.chat("继续之前的研究，重点关注超导量子比特。", session_id=session_id)
```

## 最佳实践

*   **上下文修剪**: 对于极长的会话，使用 `summarize_session` 工具生成摘要，并替换旧的消息历史以节省 Token。
*   **会话隔离**: 为不同的项目或任务使用独立的会话，避免上下文污染。
*   **元数据标记**: 使用 `update_session_info` 为会话添加标题或标签，方便后续检索。

