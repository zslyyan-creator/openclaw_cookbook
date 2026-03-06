# 事件钩子 Hooks

Hooks 是 OpenClaw 内部的一种扩展机制，允许你在系统生命周期的特定点插入自定义逻辑。

## 什么是 Hooks？

Hooks 类似于插件系统。当 OpenClaw 执行某些核心操作（如启动、停止、任务开始、任务结束）时，它会触发相应的 Hook。

## 常见的 Hook 类型

OpenClaw 提供了多种内置 Hook：

1.  **`on_startup`**：系统启动时触发，用于初始化资源。
2.  **`on_shutdown`**：系统关闭时触发，用于清理资源。
3.  **`before_task`**：任务开始前触发，可用于权限检查或参数预处理。
4.  **`after_task`**：任务成功完成后触发，可用于结果通知。
5.  **`on_error`**：任务执行出错时触发，用于错误记录和报警。

## 如何实现 Hook

你可以通过装饰器或类继承的方式来定义 Hook。

### 示例 (Python)

```python
from openclaw import hook

@hook('before_task')
def log_task_start(task_id, params):
    print(f"Task {task_id} is starting with params: {params}")

@hook('on_error')
def notify_admin(error):
    send_email("admin@example.com", "Task Error", str(error))
```

## Hooks 的优势

*   **解耦**：将核心逻辑与辅助逻辑（如日志、监控、通知）分离。
*   **灵活性**：无需修改核心代码即可扩展系统功能。
*   **可重用性**：编写一次 Hook，即可应用于多个任务或模块。

## 最佳实践

*   **保持轻量**：Hook 中的逻辑应尽可能简洁，避免阻塞主流程。
*   **异常处理**：确保 Hook 内部的错误不会导致整个系统崩溃。
*   **顺序敏感**：如果有多个 Hook 监听同一个事件，注意它们的执行顺序。
