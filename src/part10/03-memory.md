# 内存与持久化 (Memory and Persistence)

OpenClaw 的内存系统允许代理在不同会话之间共享知识，并长期记住重要的事实。通过集成向量数据库，代理可以实现语义化的知识检索。

## 内存类型

1.  **短期内存 (Short-term Memory)**: 当前会话的上下文，存储在会话历史中。
2.  **长期内存 (Long-term Memory)**: 跨会话持久化的知识，通常存储在向量数据库中。
3.  **结构化内存 (Structured Memory)**: 以键值对或数据库表的形式存储的特定事实（如用户偏好、项目状态）。

## 向量存储配置

OpenClaw 支持多种向量数据库，如 Pinecone, Weaviate 或本地的 ChromaDB。

```yaml
# memory_config.yaml
memory:
  vector_store:
    provider: "chromadb"
    path: "./memory_db"
  embedding_model: "text-embedding-3-small"
```

## 内存管理工具

OpenClaw 使用 `claude-mem` MCP 来管理长期内存：

*   `save_memory`: 保存一条新的记忆，支持添加标签和元数据。
*   `search`: 基于语义相似度搜索相关的记忆。
*   `timeline`: 获取特定记忆周围的上下文，帮助理解记忆的背景。
*   `get_observations`: 获取记忆的详细内容和原始来源。

## 实现示例：个性化助手

```python
# 1. 记录用户偏好
app.save_memory("用户喜欢使用 Python 进行数据分析，偏好简洁的代码风格。")

# 2. 在新会话中检索偏好
relevant_memories = app.search_memory("用户偏好")
# 结果：["用户喜欢使用 Python 进行数据分析..."]

# 3. 应用记忆
app.chat(f"基于用户的偏好：{relevant_memories}，请写一段数据清洗代码。")
```

## 内存工作流

1.  **观察 (Observe)**: 代理识别出值得记住的信息（如用户提到的重要事实）。
2.  **存储 (Store)**: 使用 `save_memory` 将信息存入长期内存。
3.  **检索 (Retrieve)**: 在处理新任务时，代理首先搜索相关记忆。
4.  **应用 (Apply)**: 将检索到的记忆整合到当前的提示词中，实现个性化回复。

