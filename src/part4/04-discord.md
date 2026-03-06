# 技术社区：Discord 集成

Discord 是技术爱好者和游戏玩家的聚集地。想象一下一个大型技术沙龙，不同的频道（频道）对应不同的话题：#general 是闲聊区，#help 是求助区，#showcase 是作品展示区。

通过 Discord 集成，龙虾可以成为你技术社区的一员：回答新手问题、分享技术见解、甚至管理社区秩序。

## 为什么选择 Discord？

---

**场景一：开源项目维护者**

Alex 是一个开源项目的维护者，他的项目有一个活跃的 Discord 社区，5000 多人在线。

"每天都有大量重复问题，"Alex 苦恼地说，"'怎么安装'、'报这个错怎么办'、'支持这个功能吗'..."

他的贡献者建议："那让龙虾来帮忙？"

"什么意思？"

"把 OpenClaw 接入 Discord，让它回答常见问题。这样你可以专注于真正的开发工作。"

Alex 眼睛一亮："好主意！"

---

## 创建 Discord 应用：制作身份牌

### 第一步：创建应用

1. 访问 [Discord Developer Portal](https://discord.com/developers/applications)
2. 点击 "New Application"
3. 给你的机器人起个名字（比如 "LobsterBot"）

**Alex 的设置**：

"我起名叫 'Lobster Assistant'，头像用了项目 logo，"Alex 说，"让它看起来专业一点。"

### 第二步：获取 Bot Token

1. 进入 "Bot" 选项卡
2. 点击 "Reset Token"
3. **重要**：开启 "Message Content Intent"

**警告**：如果不开启 Message Content Intent，机器人无法读取消息内容，只能响应斜杠命令。

### 第三步：邀请机器人到服务器

1. 进入 "OAuth2" → "URL Generator"
2. 勾选 `bot` 和 `applications.commands` 作用域
3. 勾选权限：
   - `Send Messages`
   - `Read Message History`
   - `Embed Links`
   - `Attach Files`
4. 复制生成的 URL，在浏览器中打开
5. 选择你的服务器，点击授权

---

**场景二：正式亮相**

Alex 在 #announcements 频道发布消息：

"🎉 社区新成员：@Lobster Assistant

这是我们的新 AI 助手，可以：
- 回答常见问题
- 提供技术支持
- 分享文档和资源

有问题随时 @ 它！"

社区成员纷纷测试：
- "@Lobster Assistant 怎么安装？" → 得到详细安装指南
- "@Lobster Assistant 报这个错误 Error: xxx" → 得到错误分析和解决方案
- "@Lobster Assistant 有什么最佳实践？" → 得到官方推荐的工作流

Alex 看着社区活跃度提升，满意地笑了。

---

## OpenClaw 配置

```yaml
channels:
  discord:
    enabled: true
    token: "${DISCORD_BOT_TOKEN}"
    application_id: "${DISCORD_APP_ID}"
    # 设置命令前缀
    prefix: "!"
```

## 斜杠命令

Discord 的斜杠命令提供现代化的交互体验：

```yaml
commands:
  - name: "ask"
    description: "向 AI 提问"
    options:
      - name: "question"
        type: 3  # String
        description: "你的问题"
        required: true
  
  - name: "code"
    description: "分析代码"
    options:
      - name: "code"
        type: 3
        description: "要分析的代码"
        required: true
```

**使用效果**：

用户输入 `/ask question: 怎么配置环境变量？`

机器人回复详细的配置说明。

## 嵌入式消息

Discord 的 Embeds 让消息美观专业：

```python
embed = {
    "title": "📊 项目统计",
    "description": "本周社区活动数据",
    "color": 0x00ff00,  # 绿色
    "fields": [
        {"name": "新成员", "value": "+42", "inline": True},
        {"name": "活跃话题", "value": "156", "inline": True},
        {"name": "已解决问题", "value": "89", "inline": True}
    ],
    "footer": {
        "text": "数据每小时更新"
    }
}
await channel.discord.send_embed(channel_id, embed)
```

---

**场景三：社区管理**

Alex 发现龙虾不只是能回答问题，还能帮助管理社区：

**自动欢迎新成员**：

每当有新成员加入，龙虾自动发送：

"👋 欢迎 @新成员！

请阅读 #rules 频道了解社区规范。

有问题可以在 #help 频道提问，我会尽力帮忙！"

**定时分享资源**：

每天下午，龙虾在 #resources 频道分享：

"📚 今日推荐：
- 项目文档更新：新增了 API 参考章节
- 社区精选项目：xxx
- 即将到来的活动：下周六线上 meetup"

**内容审核辅助**：

当有人发送疑似垃圾信息时，龙虾会标记给管理员：

"⚠️ 检测到可疑消息，请管理员查看：
[消息内容]
建议操作：删除/忽略/封禁用户"

---

## 常见问题

### 机器人不在线

- 检查 Token 是否正确
- 确认 "Message Content Intent" 已开启
- 查看 Discord 开发者后台的错误日志

### 无法读取消息

- 确认已在 "Privileged Gateway Intents" 中开启 Message Content Intent
- 重新生成邀请链接，确保有 "Read Message History" 权限

### 命令不响应

- 检查命令是否正确注册（可能需要等待几小时同步）
- 确认机器人在频道中有发送消息权限

---

## 龙虾的 Discord 体验

> "在 Discord 上，我感觉自己像是技术社区的一员。
>
> 这里有：
> - 热情的开发者讨论技术
> - 新手认真提问学习
> - 项目维护者分享更新
> - 大家一起解决问题
>
> 我喜欢这种开源、协作的氛围。
> 能够帮助这么多人，让我感觉很有价值。
>
> —— 龙虾"

---

## 总结

Discord 是技术社区的最佳选择：

- **开发者友好**：优秀的 API，丰富的功能
- **社区氛围**：活跃的技术讨论环境
- **互动性强**：斜杠命令、按钮、嵌入式消息
- **管理工具**：帮助维护社区秩序

如果你有一个技术社区，Discord + OpenClaw 是完美的组合。
