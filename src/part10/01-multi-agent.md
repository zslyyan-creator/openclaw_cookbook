# 多代理系统 (Multi-Agent Systems)

在 OpenClaw 中，多代理系统允许您协调多个具有不同专业能力的 AI 代理来完成复杂任务。通过合理的配置和路由规则，可以实现高效的任务分发和协作。

## 多 Agent 配置

在 OpenClaw 的配置文件中，您可以定义多个具有不同角色和能力的 Agent。

```yaml
# agents_config.yaml
agents:
  researcher:
    name: "研究专家"
    model: "gpt-4o"
    system_prompt: "你是一个专业的资料研究员，擅长从海量信息中提取关键事实。"
    tools: ["google_search", "web_fetch"]
    
  writer:
    name: "文案大师"
    model: "claude-3-5-sonnet"
    system_prompt: "你是一个擅长创意写作和结构化表达的作家。"
    tools: ["file_write", "git_master"]
    
  reviewer:
    name: "质量审核员"
    model: "gpt-4-turbo"
    system_prompt: "你负责审核内容的准确性、逻辑性和合规性。"
    tools: ["lsp_diagnostics"]
```

## 路由规则 (Routing Rules)

路由规则决定了用户请求或子任务如何分配给特定的 Agent。

### 1. 意图路由 (Intent-based Routing)

根据用户输入的语义意图进行路由。

```python
from openclaw import Router

router = Router()

@router.route("研究.*|调查.*")
def to_researcher(task):
    return "researcher"

@router.route("写.*|创作.*")
def to_writer(task):
    return "writer"
```

### 2. 动态分发 (Dynamic Delegation)

主代理（Orchestrator）在执行过程中动态调用子代理。

```javascript
// 在 Orchestrator 的逻辑中
const researchResult = await call_omo_agent({
  subagent_type: "researcher",
  prompt: "搜集关于可核聚变的最新商业化进展",
  run_in_background: false
});

const article = await call_omo_agent({
  subagent_type: "writer",
  prompt: `基于以下资料写一篇深度报道：${researchResult}`,
  run_in_background: false
});
```

## 协作协议

代理之间可以通过共享的 `session_id` 维持上下文一致性，或者通过显式的消息传递进行沟通。

*   **顺序协作**: A -> B -> C
*   **并行协作**: A -> [B, C] -> A (汇总)
*   **循环协作**: A <-> B (反复迭代直到满足条件)

## 实现示例：自动化研报生成

```python
def generate_report(topic):
    # 1. 路由到研究员获取数据
    data = agents['researcher'].run(f"研究主题：{topic}")
    
    # 2. 路由到作家生成初稿
    draft = agents['writer'].run(f"基于数据生成报告：{data}")
    
    # 3. 路由到审核员进行校对
    final_report = agents['reviewer'].run(f"审核并优化报告：{draft}")
    
    return final_report
```

