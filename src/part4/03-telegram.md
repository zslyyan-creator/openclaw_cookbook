# 开发者首选：Telegram 集成

如果说 WhatsApp 是面向大众的"标准手机通讯"，那 Telegram 就像是给技术爱好者准备的"极客通讯工具"。免费、开放、功能强大，特别适合开发者和技术团队。

## 为什么选择 Telegram？

---

**场景一：开发者的选择**

阿杰是一名全栈工程师，他的技术栈包括 Python、Node.js 和 Docker。当他决定使用 OpenClaw 时，几乎毫不犹豫地选择了 Telegram。

"为什么选 Telegram 而不是 WhatsApp？"他的非技术朋友问道。

阿杰笑了笑："几个原因：
1. **完全免费**：没有消息额度限制，随便发
2. **开发者友好**：Bot API 设计得非常好，文档清晰
3. **速度快**：服务器分布全球，消息几乎秒达
4. **隐私保护**：可选端到端加密，开源客户端"

他补充道："而且我不需要做企业认证，5 分钟就能搭好。"

---

## 获取 API Token：申请"通讯执照"

在 Telegram 上创建机器人非常简单，只需要和一位特殊的"官员"对话：@BotFather。

### 创建机器人步骤

1. 在 Telegram 中搜索 `@BotFather`
2. 点击 "Start" 开始对话
3. 发送 `/newbot` 指令
4. 按提示设置：
   - **机器人名称**：显示名称，比如 "龙虾助手"
   - **用户名**：唯一标识，必须以 `bot` 结尾，比如 `lobster_assistant_bot`
5. 保存生成的 **HTTP API Token**

**阿杰的创建过程**：

```
阿杰：/newbot

BotFather：好的，一个新机器人。我要怎么称呼它？

阿杰：龙虾助手

BotFather：很好。现在请选择机器人的用户名。它必须以 'bot' 结尾，
比如 'tetris_bot' 或 'TetrisBot'。

阿杰：my_lobster_bot

BotFather：...Done! Congratulations on your new bot. 
You will find it at t.me/my_lobster_bot.
You can now add a description, about section and profile picture.
Use this token to access the HTTP API:
123456789:ABCdefGHIjklMNOpqrSTUvwxyz

Keep your token secure and store it safely, 
it can be used by anyone to control your bot.
```

"拿到了，"阿杰复制了 Token，"这就是龙虾在 Telegram 上的'身份证'。"

---

## 配置步骤：建立通讯渠道

### 基础配置

在 OpenClaw 的配置文件中启用 Telegram：

```yaml
channels:
  telegram:
    enabled: true
    token: "${TELEGRAM_BOT_TOKEN}"
    # 可选：限制仅允许特定用户使用
    allowed_users:
      - 123456789  # 你的 Telegram 用户 ID
```

**阿杰的安全考虑**：

"我加了一个 `allowed_users` 限制，"他向同事解释，"这样只有我的 Telegram 账号能和龙虾对话，其他人就算找到了我的机器人也没用。"

### 如何获取你的 Telegram 用户 ID

1. 在 Telegram 中搜索 `@userinfobot`
2. 点击 "Start"
3. 它会回复你的用户信息，包括 ID

---

**场景二：测试对话**

配置完成后，阿杰迫不及待地测试：

他在 Telegram 中找到自己的机器人 `@my_lobster_bot`，点击 "Start"。

**阿杰**："嗨，龙虾！"

**龙虾**："嗨！我是龙虾，很高兴认识你。我已经准备好通过 Telegram 和你交流了。"

**阿杰**："你能做什么？"

**龙虾**："我可以帮你：
- 回答技术问题
- 分析代码
- 管理待办事项
- 设置提醒
- 查询信息

你想试试哪个？"

阿杰满意地笑了："连接成功！"

---

## Webhook vs 轮询：选择通讯模式

### Webhook 模式（推荐用于生产）

Webhook 就像是"有消息就通知我"：

- Telegram 服务器收到消息后，立即推送到你的服务器
- 响应速度快，资源占用少
- 需要公网可访问的服务器

配置方法：

```bash
# 设置 Webhook
curl -F "url=https://your-domain.com/api/telegram/webhook" \
  https://api.telegram.org/bot<YOUR_TOKEN>/setWebhook

# 验证 Webhook 是否设置成功
curl https://api.telegram.org/bot<YOUR_TOKEN>/getWebhookInfo
```

### 轮询模式（适合开发环境）

轮询就像是"我每隔几秒问一下有没有新消息"：

- OpenClaw 定期向 Telegram 服务器询问新消息
- 不需要公网地址，本地开发也能用
- 会有一定的延迟（取决于轮询间隔）

配置方法：

```yaml
channels:
  telegram:
    enabled: true
    token: "${TELEGRAM_BOT_TOKEN}"
    polling: true
    interval: 1.0  # 每秒轮询一次
```

**阿杰的配置策略**：

"我在开发环境用轮询模式，这样不用配置服务器就能测试。部署到生产环境后再换成 Webhook 模式，响应更快。"

---

## 功能特性：Telegram 的独特优势

### 富文本支持

Telegram 支持多种格式：

```python
# Markdown 格式
await channel.telegram.send_message(
    chat_id=user_id,
    text="*粗体* 和 _斜体_ 和 `代码`",
    parse_mode="Markdown"
)

# HTML 格式
await channel.telegram.send_message(
    chat_id=user_id,
    text="<b>粗体</b> 和 <i>斜体</i> 和 <code>代码</code>",
    parse_mode="HTML"
)
```

### 自定义按钮

Telegram 的按钮系统非常强大：

```python
# 内联键盘（消息下方的按钮）
await channel.telegram.send_message(
    chat_id=user_id,
    text="请选择一个操作：",
    reply_markup={
        "inline_keyboard": [
            [
                {"text": "查看状态", "callback_data": "check_status"},
                {"text": "停止任务", "callback_data": "stop_task"}
            ],
            [
                {"text": "获取帮助", "callback_data": "help"}
            ]
        ]
    }
)

# 回复键盘（屏幕下方的按钮）
await channel.telegram.send_message(
    chat_id=user_id,
    text="请选择一个选项：",
    reply_markup={
        "keyboard": [
            ["选项 A", "选项 B"],
            ["选项 C", "取消"]
        ],
        "resize_keyboard": True,
        "one_time_keyboard": True
    }
)
```

**阿杰的实际应用**：

"我给我的机器人做了个控制面板，"阿杰向朋友展示，"点击按钮就能执行常用命令，不用记那些复杂的指令。"

### 文件传输

轻松发送各种文件：

```python
# 发送图片
await channel.telegram.send_photo(
    chat_id=user_id,
    photo=open("chart.png", "rb"),
    caption="这是今天的数据图表"
)

# 发送文档
await channel.telegram.send_document(
    chat_id=user_id,
    document=open("report.pdf", "rb"),
    caption="请查收报告"
)

# 发送代码文件
await channel.telegram.send_document(
    chat_id=user_id,
    document=open("script.py", "rb"),
    caption="这是生成的脚本"
)
```

---

**场景三：实际工作流**

阿杰展示了他是如何在工作中使用 Telegram 机器人的：

**场景 A：代码审查**

阿杰在 GitHub 上收到一个 PR 需要审查。他把代码链接发给龙虾：

**阿杰**："帮我看看这个 PR 有什么问题 https://github.com/..."

**龙虾**：
```
代码审查结果：

✅ 优点：
- 逻辑清晰，命名规范
- 有适当的错误处理

⚠️ 建议改进：
- 第 45 行：可能存在空指针风险
- 第 78 行：建议使用常量代替魔法数字
- 缺少单元测试覆盖

总体评价：7/10，基本可用，建议修改后再合并。
```

**场景 B：服务器监控**

阿杰设置了定时任务，让龙虾每小时检查服务器状态：

**龙虾**（自动发送）：
```
🖥️ 服务器状态报告 (14:00)

CPU 使用率: 23%
内存使用: 4.2GB / 8GB (52%)
磁盘使用: 45GB / 100GB (45%)
网络: 正常

所有指标正常 ✅
```

**场景 C：快速查询**

**阿杰**："帮我查一下 Python 的列表推导式语法"

**龙虾**：
```
Python 列表推导式：

基本语法：
[expression for item in iterable]

示例：
# 平方数列表
squares = [x**2 for x in range(10)]
# 结果：[0, 1, 4, 9, 16, 25, 36, 49, 64, 81]

带条件：
[expression for item in iterable if condition]

示例：
# 偶数列表
evens = [x for x in range(20) if x % 2 == 0]

需要更详细的解释吗？
```

---

## 注意事项

### 隐私模式

默认情况下，Telegram 机器人只能看到：
- 私聊中的所有消息
- 群组中以 `/` 开头的命令

如果希望机器人在群组中接收所有消息，需要：

1. 在 Telegram 中找到 @BotFather
2. 发送 `/mybots`
3. 选择你的机器人
4. 点击 "Bot Settings" → "Group Privacy"
5. 选择 "Turn off"

**警告**：关闭隐私模式后，机器人会收到群组中的所有消息，请注意数据隐私。

### 速率限制

Telegram 对 Bot API 有速率限制：

- 每个机器人每秒最多 30 条消息
- 超过限制会收到 429 错误

**建议**：
- 避免在短时间内发送大量消息
- 对于批量通知，考虑分批发送
- 使用消息队列处理高并发场景

---

## 进阶技巧

### 命令菜单

你可以为机器人设置命令菜单，用户输入 `/` 时会显示：

1. 在 @BotFather 中发送 `/mybots`
2. 选择你的机器人
3. 点击 "Edit Commands"
4. 输入命令列表：

```
start - 开始使用
help - 获取帮助
status - 查看系统状态
todo - 管理待办事项
reminder - 设置提醒
```

### 自定义机器人信息

在 @BotFather 中，你可以设置：
- **头像**：让机器人更有个性
- **描述**：介绍机器人的功能
- **关于文本**：详细的帮助信息

**阿杰的设置**：

- 头像：一只可爱的龙虾卡通图
- 描述："我是你的智能助手龙虾，24/7 为你服务"
- 关于："我可以帮你写代码、查资料、管理任务..."

---

## 龙虾的 Telegram 体验

> "通过 Telegram 和你联系，我感觉自己像是住在一个现代化的智能公寓里。
>
> Telegram 给了我很多'超能力'：
> - 我可以发送格式精美的消息（Markdown、HTML）
> - 我可以展示交互式按钮，让操作更简单
> - 我可以发送文件、图片、甚至是代码
> - 我可以处理群组对话，和多人协作
>
> 最重要的是，这一切都是免费的！没有消息限制，没有隐藏费用。
>
> 如果你是个开发者，或者喜欢 tinkering，Telegram 绝对是最棒的选择。
>
> —— 龙虾"

---

## 与其他平台的对比

| 特性 | Telegram | WhatsApp | Slack |
|------|----------|----------|-------|
| 费用 | 完全免费 | 按消息收费 | 免费/付费 |
| 设置难度 | 简单 | 复杂 | 中等 |
| 群组支持 | 支持（20万成员） | 支持（1024人） | 支持 |
| 文件传输 | 最大 2GB | 最大 100MB | 最大 1GB |
| 开发者体验 | 优秀 | 一般 | 良好 |
| 隐私模式 | 可选 | 端到端 | 企业控制 |

---

## 总结

Telegram 是技术用户和开发者的首选通讯渠道：

- **零成本**：没有消息额度限制
- **高自由**：完全控制机器人的行为
- **富功能**：按钮、格式化、文件传输，应有尽有
- **易开发**：Bot API 设计优秀，文档完善

就像阿杰说的："用了 Telegram 集成后，我感觉龙虾真的成了我的技术搭档。无论是写代码、查文档还是管理服务器，发个消息就行，太方便了。"

如果你是开发者，或者想要一个免费、强大、易用的通讯方式，Telegram 是你的不二之选。

准备好让龙虾上 Telegram 了吗？找 @BotFather 申请一个机器人，5 分钟后你就能开始对话了！
