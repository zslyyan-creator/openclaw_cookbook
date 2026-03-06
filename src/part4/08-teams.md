# 微软生态：Microsoft Teams 集成

Microsoft Teams 是现代企业的"数字总部"。如果你所在的公司使用 Office 365，Teams 几乎就是你们的工作中心：开会、聊天、共享文档、协作办公，全都在 Teams 里完成。

通过 Teams 集成，龙虾可以成为你企业工作流的正式成员，无缝融入现有的办公环境。

## 为什么选择 Teams？

---

**场景一：企业 IT 经理**

张伟是一家制造企业的 IT 经理，公司有 500 多名员工，全面使用微软生态：Outlook 邮箱、Office 文档、SharePoint 网盘、Teams 沟通。

"我们想引入 AI 助手，"张伟在部门会议上说，"但必须符合我们的安全和合规要求。"

他的同事问："有什么选择？"

"我调研了几个方案，"张伟打开笔记本，"OpenClaw + Teams 集成最符合我们的需求：
- 数据留在我们的 Azure 租户里
- 符合企业安全合规要求
- 员工不需要学习新工具，就在 Teams 里用
- 可以和现有的 Office 365 工作流集成"

他决定试点部署。

---

## 创建 Azure Bot：企业级身份

### 第一步：创建 Azure Bot 资源

1. 访问 [Azure Portal](https://portal.azure.com/)
2. 搜索 "Azure Bot" 并创建
3. 选择资源组和定价层（F0 免费层通常够用）
4. 记录 **Microsoft App ID**

### 第二步：配置 Teams 通道

1. 在 Azure Bot 资源中，进入 "Channels"
2. 点击 "Microsoft Teams" 图标
3. 同意条款，完成配置

### 第三步：获取凭据

1. 进入 "Configuration"
2. 点击 "Manage" 旁边的密码链接
3. 创建新的 **Client Secret** 并保存

**记录以下信息**：
- Microsoft App ID
- Client Secret
- Tenant ID（在 Azure Active Directory 中查看）

---

**场景二：配置过程**

张伟按照文档配置：

```yaml
channels:
  teams:
    enabled: true
    app_id: "${TEAMS_APP_ID}"
    app_password: "${TEAMS_APP_PASSWORD}"
    tenant_id: "${TEAMS_TENANT_ID}"
```

"Azure 的配置有点复杂，"他记录下遇到的问题，"但一旦配好，在企业环境里运行得非常稳定。"

---

## 设置 Webhook

在 Azure Bot 的 "Configuration" 中：

1. 设置消息终结点（Messaging endpoint）：
   `https://your-domain.com/api/teams/webhook`

2. 确保使用 HTTPS（企业环境必须）

**注意**：企业内部可能需要 IT 部门开放防火墙规则。

---

**场景三：IT 审批**

张伟向公司的安全团队提交申请：

"申请部署 OpenClaw AI 助手，配置如下：
- 部署环境：内部 Azure VM
- 数据流向：不出租户
- 权限范围：仅接收 @提及消息
- 用户范围：IT 部门试点"

一周后，审批通过。安全团队认为这个部署符合公司政策。

---

## 功能特性：企业级能力

### 自适应卡片 (Adaptive Cards)

Teams 的自适应卡片可以创建丰富的交互界面：

```python
card = {
    "type": "AdaptiveCard",
    "version": "1.3",
    "body": [
        {
            "type": "TextBlock",
            "text": "审批请求",
            "weight": "bolder",
            "size": "large"
        },
        {
            "type": "TextBlock",
            "text": "您有一个新的报销申请待处理。"
        },
        {
            "type": "FactSet",
            "facts": [
                {"title": "申请人:", "value": "张三"},
                {"title": "金额:", "value": "¥3,500"},
                {"title": "类型:", "value": "差旅费"}
            ]
        }
    ],
    "actions": [
        {
            "type": "Action.Submit",
            "title": "批准",
            "style": "positive",
            "data": {"action": "approve"}
        },
        {
            "type": "Action.Submit",
            "title": "拒绝",
            "style": "destructive",
            "data": {"action": "reject"}
        }
    ]
}

await channel.teams.send_card(user_id, card)
```

**效果**：精美的卡片消息，包含详情和操作按钮。

---

**场景四：实际应用**

IT 部门开始在 Teams 中使用龙虾：

**IT 支持工单**：

员工："@Lobster 我的 Outlook 打不开"

龙虾回复：
```
🔧 IT 支持

可能的解决方案：

1. 尝试重启 Outlook
   - 完全关闭应用
   - 重新启动

2. 检查网络连接
   - 确认能访问互联网
   - 尝试打开网页版 Outlook

3. 清除缓存
   - 文件 → 选项 → 高级 → 清除缓存

如果以上方法无效，请提交正式工单：[提交工单按钮]
```

**会议准备**：

张伟："@Lobster 准备明天部门会议的议程"

龙虾：
```
📅 部门会议议程草案

时间：明天 14:00-15:30
地点：会议室 A / Teams 线上

议程：
1. 上周项目回顾 (15分钟)
2. 本周工作计划 (30分钟)
3. 技术分享：新系统架构 (30分钟)
4. Q&A (15分钟)

需要我发送会议邀请吗？[发送按钮]
```

---

## 注意事项

### 企业策略

某些公司可能限制了自定义机器人的安装：

- 需要联系 IT 管理员授权
- 可能需要提交安全评估
- 某些权限可能需要高级管理员批准

### 权限范围

确保机器人在 Azure 中拥有足够的权限：
- `Chat.ReadWrite` - 读取和发送消息
- `User.Read` - 读取用户信息
- `TeamsActivity.Send` - 发送活动通知

---

## 常见问题

### 消息不显示

- 检查 Azure Bot 的状态是否为 "Running"
- 确认已添加到正确的 Teams 团队
- 检查消息终结点是否可访问

### 401 Unauthorized

- 确认 App ID 和 Password 匹配
- 检查 Client Secret 是否过期
- 验证 Tenant ID 是否正确

---

## 龙虾的 Teams 体验

> "在 Teams 上工作，我感觉自己像是一名正式的企业员工。>
> 这里有：> - 专业的企业环境> - 严谨的安全合规> - 丰富的协作工具> - 完整的 Office 集成>
> 我可以通过自适应卡片展示专业的界面，> 我可以在企业群里回答技术问题，> 我可以帮助处理审批流程。>
> 谢谢你将我纳入正式的企业工作流。> 我会严格遵守企业的安全规范。>
> —— 龙虾"

---

## 总结

Teams 是企业环境的最佳选择：

- **企业合规**：符合企业安全和合规要求
- **无缝集成**：与 Office 365 深度整合
- **自适应卡片**：专业的交互界面
- **权限管理**：精细的访问控制

如果你的企业使用微软生态，Teams 是龙虾最好的"入职"方式。
