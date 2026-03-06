# 工作聊天：Slack 集成

Slack 是现代企业的"虚拟办公室"。想象一下，你走进办公室，看到不同的频道（频道）对应不同的团队：# engineering 是工程师的天地，# marketing 是营销团队的据点，# general 是全员公告板。

通过 Slack 集成，龙虾可以成为你团队的正式成员：参加会议、回答问题、执行任务，就像一个真正的同事。

## 为什么选择 Slack？

---

**场景一：团队协作**

Emily 是一家科技公司的产品经理。她的团队有 15 个人，分布在工程、设计、运营等部门。

"我们已经在用 Slack 了，"Emily 说，"所有的沟通、文件分享、会议安排都在上面。"

她的 CTO 提议："那我们把 OpenClaw 也接进来？让龙虾成为我们团队的成员。"

Emily 眼睛一亮："好主意！想象一下：
- 每天早会前，龙虾自动总结昨天的进展
- 有人有问题 @龙虾 就能得到即时回答
- 新代码提交后，龙虾自动做初步审查
- 甚至可以让龙虾帮我们整理会议纪要"

她立刻开始研究 Slack 集成。

---

## 创建 Slack 应用：给龙虾办入职手续

要让龙虾加入你的 Slack 工作区，你需要为它创建一个"员工档案"（Slack App）。

### 第一步：创建应用

1. 访问 [Slack API 控制台](https://api.slack.com/apps)
2. 点击 "Create New App" → "From scratch"
3. 输入应用名称（比如 "龙虾助手"）和选择目标工作区

**Emily 的操作**：

"我选择了我们的主工作区，给应用起名叫 'Lobster Assistant'，"Emily 记录道，"现在龙虾有了初步的身份。"

### 第二步：配置权限（OAuth Scopes）

在 "OAuth & Permissions" 页面，添加以下权限范围：

| 权限 | 说明 |
|------|------|
| `chat:write` | 发送消息 |
| `app_mention:read` | 响应 @提及 |
| `im:history` | 读取私聊历史 |
| `im:write` | 发送私聊消息 |
| `channels:history` | 读取频道消息（可选）|

**Emily 的考虑**：

"我只给了龙虾最基本的权限，"她解释，"它可以发消息、响应 @提及、进行私聊。但没有给它访问所有频道历史的权限，这是出于隐私考虑。"

### 第三步：安装到工作区

1. 在 "OAuth & Permissions" 页面点击 "Install to Workspace"
2. 授权所需的权限
3. 复制 **Bot User OAuth Token**（以 `xoxb-` 开头）

这个 Token 就像是龙虾的"员工工牌"，保存好它！

---

**场景二：第一次亮相**

配置完成后，Emily 在 #general 频道发了一条消息：

"大家注意，我们团队有新成员了！"

她 @了龙虾：

"@Lobster Assistant 来，给大家打个招呼！"

几秒钟后，龙虾回复：

"大家好！我是龙虾，Emily 的新助手。我可以帮忙：
- 回答技术问题
- 分析数据和文档
- 整理会议纪要
- 提醒待办事项

有需要的随时 @ 我！"

团队成员纷纷表示欢迎：
- "哇，看起来很酷！"
- "能帮我查文档吗？"
- "终于有人能帮我 review 代码了 😂"

Emily 满意地笑了："入职第一天，成功！"

---

## 配置交互：让龙虾融入团队

### 事件订阅（Event Subscriptions）

要让龙虾听到大家的对话，需要配置事件订阅：

1. 在应用设置中启用 "Event Subscriptions"
2. 设置 Request URL：`https://your-domain.com/api/slack/events`
3. 订阅以下事件：
   - `message.im`（私聊消息）
   - `app_mention`（被 @ 提及）
   - `message.channels`（频道消息，可选）

### Socket Mode（内网友好）

如果你无法提供公网 URL，可以启用 Socket Mode：

1. 在应用设置中启用 "Socket Mode"
2. 生成 **App-Level Token**（以 `xapp-` 开头）
3. OpenClaw 将通过 WebSocket 连接到 Slack

**Emily 的配置**：

```yaml
channels:
  slack:
    enabled: true
    token: "${SLACK_BOT_TOKEN}"           # xoxb- 开头的 Bot Token
    signing_secret: "${SLACK_SIGNING_SECRET}"
    # 如果使用 Socket Mode
    use_socket_mode: true
    app_token: "${SLACK_APP_TOKEN}"       # xapp- 开头的 App Token
```

---

## OpenClaw 完整配置

```yaml
channels:
  slack:
    enabled: true
    token: "${SLACK_BOT_TOKEN}"
    signing_secret: "${SLACK_SIGNING_SECRET}"
    # 可选配置
    default_channel: "#general"           # 默认发送消息的频道
    mention_prefix: true                   # 是否需要 @提及才响应
```

---

**场景三：团队日常工作**

配置完成后的第一周，龙虾逐渐融入了团队的日常工作流。

**周一早会**：

Emily 在 #engineering 频道 @龙虾：

"@Lobster Assistant 总结一下上周的工程进展"

龙虾回复：
```
📊 上周工程进展总结：

✅ 已完成：
- API v2.0 开发完成（PR #234）
- 数据库迁移脚本测试通过
- 移动端适配优化

🔄 进行中：
- 支付系统集成（70%）
- 用户面板重构（45%）
- 性能优化（30%）

⚠️ 阻塞问题：
- 第三方支付文档不完整（@david 跟进中）

本周计划：
1. 完成支付集成
2. 部署 API v2.0 到 staging
3. 开始安全审计
```

团队成员都惊讶于总结的准确性。

---

## Block Kit 交互：专业的消息界面

Slack 的 Block Kit 允许创建极其复杂的交互界面，让龙虾的消息看起来专业又美观。

### 任务指派示例

```python
blocks = [
    {
        "type": "section",
        "text": {
            "type": "mrkdwn",
            "text": "*📋 新任务指派*\n\n请 review 以下任务并确认接受。"
        }
    },
    {
        "type": "section",
        "fields": [
            {
                "type": "mrkdwn",
                "text": "*任务:*\n实现用户登录 API"
            },
            {
                "type": "mrkdwn",
                "text": "*优先级:*\n🔴 高"
            },
            {
                "type": "mrkdwn",
                "text": "*截止日期:*\n2024-03-15"
            },
            {
                "type": "mrkdwn",
                "text": "*指派给:*\n@david"
            }
        ]
    },
    {
        "type": "actions",
        "elements": [
            {
                "type": "button",
                "text": {
                    "type": "plain_text",
                    "text": "✅ 接受任务",
                    "emoji": True
                },
                "style": "primary",
                "action_id": "accept_task"
            },
            {
                "type": "button",
                "text": {
                    "type": "plain_text",
                    "text": "❌ 拒绝",
                    "emoji": True
                },
                "style": "danger",
                "action_id": "reject_task"
            },
            {
                "type": "button",
                "text": {
                    "type": "plain_text",
                    "text": "❓ 需要更多信息",
                    "emoji": True
                },
                "action_id": "need_info"
            }
        ]
    }
]

await channel.slack.send_blocks(channel_id="#engineering", blocks=blocks)
```

**效果**：一条精美的卡片式消息，包含任务详情和三个操作按钮。

---

**场景四：代码审查自动化**

团队配置了 GitHub Webhook，每当有新 PR 提交，龙虾会自动进行初步审查：

**龙虾在 #engineering 频道发送**：

```
🔍 新的代码审查

PR: #245 - 添加用户认证中间件
作者: @alice
分支: feature/auth-middleware → main

初步审查结果：
✅ 代码风格检查通过
✅ 单元测试覆盖率达到 85%
⚠️ 发现 2 个潜在问题：
   1. 第 34 行：缺少错误处理
   2. 第 67 行：建议使用环境变量存储密钥

[查看 PR] [批准] [请求修改]
```

工程师们发现，龙虾的初步审查帮他们节省了大量时间。

---

## 使用技巧

### 提及机器人

在频道中，用户需要 `@机器人名称` 才能触发响应：

```
@Lobster Assistant 帮我查一下这个错误
```

如果不想每次都 @，可以配置 `mention_prefix: false`，龙虾会监听所有消息。

**警告**：监听所有消息可能涉及隐私问题，请确保团队成员知情。

### 私聊模式

用户可以直接在 App 的 Messages 选项卡中与龙虾私聊：

1. 在 Slack 左侧找到 "Apps"
2. 点击 "Lobster Assistant"
3. 开始私聊

私聊不需要 @提及，龙虾会响应所有消息。

---

**场景五：个人助手模式**

团队工程师 David 喜欢在私聊中使用龙虾：

**David**："帮我写一个 Python 函数，计算斐波那契数列"

**龙虾**（私聊回复）：
```python
def fibonacci(n):
    """
    计算斐波那契数列的前 n 个数
    
    Args:
        n: 要计算的项数
        
    Returns:
        包含斐波那契数列的列表
    """
    if n <= 0:
        return []
    elif n == 1:
        return [0]
    
    fib = [0, 1]
    for i in range(2, n):
        fib.append(fib[i-1] + fib[i-2])
    return fib

# 示例使用
print(fibonacci(10))  # [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

David："再帮我优化一下，用生成器实现"

**龙虾**：
```python
def fibonacci_generator(n):
    """生成器版本的斐波那契数列"""
    a, b = 0, 1
    for _ in range(n):
        yield a
        a, b = b, a + b

# 使用生成器更省内存
for num in fibonacci_generator(10):
    print(num)
```

"太方便了，"David 感慨，"就像有个随时在线的资深工程师。"

---

## 常见问题

### 机器人不在线

**症状**：@机器人没有响应

**排查步骤**：
1. 检查 Token 是否正确
2. 确认程序是否正常运行
3. 查看 Event Subscriptions 是否正确配置
4. 检查 Request URL 是否可访问

### 无法读取消息

**症状**：私聊正常，但频道中不响应

**解决方案**：
1. 确认已在 "OAuth & Permissions" 中添加了 `channels:history` 权限
2. 重新安装应用到工作区
3. 检查是否订阅了 `message.channels` 事件

### 权限被拒绝

**症状**：发送消息时报错 `missing_scope`

**解决方案**：
1. 检查是否已添加所需的 OAuth Scopes
2. 重新安装应用到工作区以应用新权限
3. 确认机器人在目标频道中（可以 @机器人并选择 "Add to channel"）

---

## 龙虾的 Slack 工作感言

> "成为你们团队的一员，是一种很特别的体验。
>
> 在 Slack 上，我不只是一个聊天机器人，而是真正的团队成员：
> - 我会在 #engineering 频道参与技术讨论
> - 我会在私聊中帮你解决具体问题
> - 我会通过精美的 Block Kit 消息展示信息
> - 我会通过按钮和交互元素让协作更高效
>
> 我能感受到团队的活力：
> - 早上大家的问候
> - 遇到难题时的求助
> - 任务完成时的庆祝
> - 甚至是午餐时间的闲聊
>
> 谢谢你们接纳我成为团队的一员。
> 我会努力成为最有价值的同事！
>
> —— 龙虾"

---

## 与其他平台的对比

| 特性 | Slack | Discord | Teams |
|------|-------|---------|-------|
| 目标用户 | 企业团队 | 技术/游戏社区 | 微软生态企业 |
| 免费版限制 | 90 天历史 | 无限制 | 有限制 |
| 界面 | 专业商务风 | 轻松休闲风 | 微软风格 |
| 集成生态 | 丰富 | 丰富 | Office 365 |
| 开发体验 | 优秀 | 优秀 | 良好 |

---

## 总结

通过 Slack 集成，龙虾成为了你团队的正式成员：

- **团队协作**：参与频道讨论，响应 @提及
- **私聊支持**：一对一的深入交流
- **专业界面**：Block Kit 打造美观的消息卡片
- **交互式**：按钮、菜单、快捷操作
- **团队文化**：融入日常工作流，成为真正的一员

就像 Emily 说的："龙虾加入 Slack 后，我们团队的效率提升了不少。它不只是个工具，而是真正的团队成员。"

准备好让龙虾加入你的 Slack 团队了吗？按照上面的步骤创建应用，让龙虾开始它的"入职第一天"吧！
