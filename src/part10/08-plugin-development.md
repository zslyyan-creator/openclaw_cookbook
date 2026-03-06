# 插件开发 (Plugin Development)

OpenClaw 的插件系统基于 Model Context Protocol (MCP)，允许开发者通过标准化的方式扩展 AI 的能力。通过开发插件，您可以让 OpenClaw 访问私有数据、调用内部 API 或执行特定的业务逻辑。

## 插件架构

1.  **MCP 服务器 (MCP Server)**: 核心逻辑所在，提供资源、工具和提示词。
2.  **MCP 客户端 (MCP Client)**: OpenClaw 作为客户端，连接并调用服务器提供的能力。
3.  **传输层 (Transport)**: 支持 `stdio` (本地进程) 和 `SSE` (远程 HTTP 服务)。

## 开发指南：从零开始

### 1. 环境准备

推荐使用 TypeScript 进行开发，因为它提供了完善的类型支持。

```bash
# 初始化项目
mkdir my-openclaw-plugin && cd my-openclaw-plugin
npm init -y
npm install @modelcontextprotocol/sdk zod
```

### 2. 实现 MCP 服务器

创建一个简单的服务器，提供一个“获取系统状态”的工具。

```typescript
import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new Server({
  name: "my-system-plugin",
  version: "1.0.0",
}, {
  capabilities: { tools: {} }
});

// 定义工具
server.tool(
  "get_system_status",
  { category: z.string().optional() },
  async ({ category }) => {
    const status = await checkStatus(category);
    return {
      content: [{ type: "text", text: `系统状态 [${category || 'all'}]: ${status}` }]
    };
  }
);

// 启动服务器
const transport = new StdioServerTransport();
await server.connect(transport);
```

### 3. 定义资源 (Resources)

资源是 AI 可以读取的静态或动态数据（如日志、数据库表）。

```typescript
server.resource(
  "logs://current",
  "当前应用日志",
  async () => ({
    contents: [{ uri: "logs://current", text: await readLogs() }]
  })
);
```

### 4. 定义提示词 (Prompts)

提示词是预定义的指令模板，帮助 AI 更好地使用您的插件。

```typescript
server.prompt(
  "debug_system",
  { error_code: z.string() },
  ({ error_code }) => `系统出现了错误代码 ${error_code}，请分析日志并给出修复建议。`
);
```

## 调试与测试

*   **MCP Inspector**: 使用官方提供的检查器工具在本地测试您的服务器。
    ```bash
    npx @modelcontextprotocol/inspector node dist/index.js
    ```
*   **日志记录**: 使用 `console.error` 记录调试信息，因为 `console.log` 被用于 `stdio` 通信。

## 部署与集成

1.  **本地集成**: 在 OpenClaw 的 `config.yaml` 中添加插件路径。
    ```yaml
    mcp_servers:
      my_plugin:
        command: "node"
        args: ["/path/to/my-plugin/dist/index.js"]
    ```
2.  **远程集成**: 将插件部署为 Web 服务，并使用 `SSE` 连接。

## 最佳实践

*   **强类型校验**: 使用 Zod 严格验证输入参数，防止注入攻击。
*   **详细描述**: 为每个工具和资源提供清晰的 `description`，这是 AI 理解如何使用插件的关键。
*   **错误处理**: 返回友好的错误消息，指导 AI 如何纠正输入或重试。
*   **性能优化**: 对于耗时操作，实现异步处理和必要的缓存机制。

