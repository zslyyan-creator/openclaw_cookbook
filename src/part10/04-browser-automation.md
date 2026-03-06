# 浏览器自动化 (Browser Automation)

OpenClaw 通过 Playwright MCP 提供了强大的浏览器自动化能力，允许代理像人类一样与网页交互。这对于数据抓取、自动化测试和执行复杂的 Web 任务至关重要。

## Playwright 集成

OpenClaw 内置了对 Playwright 的支持，可以通过简单的配置启用。

```yaml
# browser_config.yaml
browser:
  headless: true # 是否隐藏浏览器界面
  viewport: { width: 1280, height: 720 }
  user_agent: "Mozilla/5.0 ..."
```

## 核心功能与工具

### 1. 导航与页面操作

*   `navigate`: 访问指定 URL。
*   `click`: 点击页面上的元素（支持 CSS 选择器、XPath）。
*   `fill`: 在输入框中填写内容。
*   `press`: 模拟按键操作（如 Enter, Tab）。

### 2. 数据提取

*   `get_text`: 提取指定元素的文本内容。
*   `get_attribute`: 获取元素的属性（如 href, src）。
*   `evaluate`: 在浏览器上下文中执行自定义 JavaScript，用于处理复杂的逻辑。

### 3. 视觉与截图

*   `screenshot`: 捕获当前页面的截图，支持全屏或特定元素。
*   `look_at`: 结合多模态模型分析截图内容，实现“视觉驱动”的自动化。

## 进阶技巧：处理动态内容

许多现代网页使用 React 或 Vue 异步加载内容。OpenClaw 提供了多种等待机制：

*   `wait_for_selector`: 等待特定元素出现在 DOM 中。
*   `wait_for_load_state`: 等待页面达到特定状态（如 `networkidle`）。

## 实现示例：自动化机票比价

```javascript
// 1. 访问比价网站
await navigate({ url: "https://flights.example.com" });

// 2. 填写出发地和目的地
await fill({ selector: "#from", value: "北京" });
await fill({ selector: "#to", value: "上海" });
await click({ selector: "#search-btn" });

// 3. 等待结果加载
await wait_for_load_state({ state: "networkidle" });

// 4. 提取最低价格
const prices = await evaluate({
  script: "Array.from(document.querySelectorAll('.price')).map(el => el.innerText)"
});
console.log(`找到的最低价格是：${Math.min(...prices)}`);

// 5. 截图保存结果
await screenshot({ path: "flight-prices.png" });
```

## 视觉验证 (Visual Verification)

OpenClaw 不仅能读取 HTML，还能通过 `look_at` 工具分析截图。这对于处理复杂的 UI、验证布局或识别非文本内容（如验证码或图表）非常有用。

## 错误处理与重试

浏览器自动化经常会遇到网络延迟、动态内容加载或反爬虫机制。

*   **隐式等待**: Playwright 会自动等待元素可操作。
*   **显式等待**: 使用 `wait_for_load_state` 确保页面完全加载。
*   **重试逻辑**: 在脚本中实现重试机制以应对偶发性失败。

## 安全与隐私

*   **无头模式 (Headless)**: 默认情况下，浏览器在后台运行，不显示界面。
*   **会话隔离**: 每个自动化任务都在干净的浏览器上下文中运行。
*   **凭据管理**: 避免在脚本中硬编码密码，使用环境变量或安全存储。

