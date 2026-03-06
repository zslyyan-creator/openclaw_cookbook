# 浏览器插件 (Browser Extension)

OpenClaw 浏览器插件将 AI 的能力直接带入您的日常浏览体验中。它不仅是一个聊天窗口，更是一个能够理解和操作当前网页的智能助手。

## 核心功能

1.  **侧边栏交互 (Sidebar Interaction)**: 在任何网页上随时呼出 OpenClaw 助手，支持多会话切换。
2.  **上下文感知 (Context Awareness)**: 自动读取当前页面的 DOM 结构、文本内容和元数据，无需手动复制粘贴。
3.  **页面操作 (Page Actions)**: 允许 AI 直接在当前页面执行操作，如填写表单、点击按钮或提取特定数据。
4.  **快捷命令 (Quick Commands)**: 通过右键菜单或快捷键快速触发常用任务（如“总结此页面”、“翻译选定文本”）。

## 安装与配置

*   **安装**: 从 Chrome 网上应用店或 Firefox 附加组件商店下载。
*   **连接**: 输入您的 OpenClaw 服务器地址和 API 密钥。
*   **权限**: 授予插件访问网页内容和执行脚本的权限，以实现完整的自动化功能。

## 使用场景：智能网页总结

当您访问一篇长文章时，可以点击插件图标并输入：
> “总结这篇文章的核心观点，并列出 3 个关键事实。”

插件会自动提取页面正文，发送给 OpenClaw 后端，并在侧边栏显示结果。

## 进阶功能：自动化填表

您可以预先在 OpenClaw 中存储您的个人资料（如姓名、地址、联系方式）。当遇到复杂的在线表格时，只需对插件说：
> “帮我填写这个注册表单。”

插件会识别表单字段，并根据您的资料自动填充。

## 开发者模式

您可以为插件编写自定义脚本（Content Scripts），以扩展其在特定网站上的功能。

```javascript
// 示例：在特定电商网站上添加“价格历史”按钮
chrome.runtime.onMessage.addListener((request, sender, sendResponse) => {
  if (request.action === "add_price_history") {
    const btn = document.createElement("button");
    btn.innerText = "查看价格历史";
    document.querySelector(".product-price").appendChild(btn);
  }
});
```

