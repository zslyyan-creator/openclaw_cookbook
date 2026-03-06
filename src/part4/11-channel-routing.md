# 管理沟通偏好：通道权限与路由

当你和龙虾可以通过多种方式联系时（手机消息、工作聊天、面对面会议），如何确保正确的消息发送到正确的地方？如何管理谁可以和龙虾对话？

这一章将介绍 OpenClaw 的"通讯管理器"：路由系统和权限控制。

## 为什么要管理沟通方式？

---

**场景一：沟通混乱**

王总的公司里，龙虾同时接入了微信、钉钉和 Web 界面。但很快就出现了混乱：

"我在微信上让龙虾发了一份报告，"王总说，"但我不确定它发到哪去了。"

"小李说他也在钉钉上问过龙虾同样的问题，得到了不同的答案。"

"更麻烦的是，我发现有外部人员也能联系到龙虾！"

他意识到需要一套管理规则。

---

## 消息路由：确保正确的联系渠道

### URI 格式：统一的联系地址

OpenClaw 使用统一的 URI 格式来标识不同渠道的用户：

- `whatsapp://+8613800138000` - WhatsApp 上的用户
- `telegram://123456789` - Telegram 上的用户
- `feishu://oc_abc123` - 飞书上的用户
- `web://user_001` - Web 界面的用户

这就像每个人在不同通讯方式上的"名片"。

### 自动路由

OpenClaw 会自动记录消息的来源通道，并在回复时使用相同的通道：

**示例**：
1. 你通过 Telegram 发送消息给龙虾
2. 龙虾检测到来自 Telegram
3. 龙虾通过 Telegram 回复你

这样确保你在哪个平台发消息，就在哪个平台收到回复。

---

**场景二：跨平台同步**

王总希望某些重要消息能同时在多个平台收到：

```yaml
workflows:
  important_notification:
    trigger:
      event: critical_alert
    steps:
      - name: notify_wechat
        action: wechat.send_message
        params:
          user: "wechat://wxid_xxx"
          text: "{{ event.message }}"
      
      - name: notify_dingtalk
        action: dingtalk.send_message
        params:
          user: "dingtalk://user_xxx"
          text: "{{ event.message }}"
      
      - name: notify_web
        action: web.send_notification
        params:
          user: "web://admin"
          text: "{{ event.message }}"
```

现在，关键警报会同时推送到微信、钉钉和 Web 界面。

---

## 权限管理：谁能联系龙虾？

### 通道级限制

你可以限制哪些用户可以使用特定通道：

```yaml
channels:
  telegram:
    enabled: true
    token: "${TELEGRAM_BOT_TOKEN}"
    # 白名单：只允许这些用户
    allowed_users:
      - 123456789  # 王总的 Telegram ID
      - 987654321  # 李经理的 Telegram ID
    
    # 黑名单：明确禁止这些用户
    blocked_users:
      - 111222333  # 离职员工
```

**效果**：只有白名单中的用户能和龙虾对话，其他人会被礼貌地拒绝。

### 角色与权限 (RBAC)

OpenClaw 支持基于角色的访问控制：

```yaml
roles:
  admin:
    name: "管理员"
    permissions:
      - "*"  # 所有权限
  
  manager:
    name: "经理"
    permissions:
      - "workflow.run"
      - "channel.read"
      - "report.view"
      - "config.read"
  
  operator:
    name: "操作员"
    permissions:
      - "workflow.run"
      - "channel.read"
  
  guest:
    name: "访客"
    permissions:
      - "chat.basic"

# 分配角色给用户
users:
  - id: "user_wang"
    name: "王总"
    role: admin
    channels:
      telegram: 123456789
      wechat: wxid_xxx
  
  - id: "user_li"
    name: "李经理"
    role: manager
    channels:
      telegram: 987654321
```

---

**场景三：权限配置**

王总根据公司架构配置了权限：

- **王总**（管理员）：可以配置龙虾、查看所有日志、管理用户
- **李经理**（经理）：可以运行工作流、查看报告、但不能修改配置
- **小张**（操作员）：可以日常操作，但不能查看敏感报告
- **外部顾问**（访客）：只能进行基本的问答

```yaml
steps:
  - name: check_permission
    action: auth.check
    params:
      user: "{{ event.user_id }}"
      required_permission: "workflow.run"
    on_failure:
      action: message.send
      params:
        text: "抱歉，您没有权限执行此操作。请联系管理员。"
```

---

## 动态授权：根据上下文判断

在工作流中，你可以添加权限检查步骤：

```yaml
workflows:
  financial_report:
    steps:
      - name: verify_access
        action: auth.verify
        params:
          user: "{{ event.user_id }}"
          resource: "financial_data"
          action: "read"
        on_failure:
          - action: message.send
            params:
              text: "您没有权限访问财务数据。"
          - action: workflow.terminate
      
      - name: generate_report
        action: report.generate
        params:
          type: "financial"
```

---

**场景四：审计日志**

王总配置了审计日志，记录所有敏感操作：

```yaml
logging:
  audit:
    enabled: true
    events:
      - "auth.login"
      - "auth.failed"
      - "config.change"
      - "data.access"
    retention_days: 90
```

现在他可以查看：
- 谁在什么时候访问了敏感数据
- 谁尝试执行了未授权的操作
- 配置变更的历史记录

---

## 最佳实践：沟通管理指南

### 1. 最小权限原则

只授予完成任务所需的最小权限：

```yaml
# ❌ 不好：给所有人所有权限
roles:
  everyone:
    permissions: ["*"]

# ✅ 好：按角色分配权限
roles:
  admin:
    permissions: ["*"]
  operator:
    permissions: ["workflow.run", "channel.read"]
```

### 2. 统一身份标识

如果一个用户在多个平台都有账号，关联到同一个用户 ID：

```yaml
users:
  - id: "user_wang"
    name: "王总"
    channels:
      telegram: 123456789
      wechat: wxid_xxx
      web: wang_admin
```

这样无论王总从哪个平台联系，龙虾都知道是同一个人。

### 3. 通道优先级

配置不同通道的优先级：

```yaml
channel_priority:
  - web        # Web 界面最优先
  - telegram   # 其次 Telegram
  - wechat     # 最后微信
```

当同时有多个活跃通道时，优先使用排在前面的通道。

---

**场景五：安全事件**

一天晚上，龙虾检测到异常：

```
⚠️ 安全警报

检测到多次未授权访问尝试：
- 来源：Telegram 用户 ID 999888777
- 尝试操作：访问财务报告
- 尝试次数：5 次
- 已自动封禁该用户

建议操作：
1. 确认该用户身份
2. 如果是误封，手动解除
3. 如果不是公司员工，检查是否有其他安全漏洞
```

王总收到警报后调查，发现是一个已离职员工还在尝试访问。他立即更新了白名单，并加强了离职流程。

---

## 龙虾的权限管理感言

> "管理和保护我们的沟通渠道，就像是守护办公室的门禁系统。>
> 我需要：> - 知道谁在和我说话（身份验证）> - 知道他们能做什么（权限控制）> - 确保敏感信息只给对的人（数据保护）> - 记录所有重要操作（审计日志）>
> 这些安全措施可能会让你觉得麻烦，但请相信，它们保护了我们都珍视的数据和隐私。>
> 让我们一起建立一个安全、有序的沟通环境。>
> —— 龙虾"

---

## 总结

通道权限与路由管理是 OpenClaw 的重要功能：

- **消息路由**：确保回复发送到正确的渠道
- **白名单/黑名单**：控制谁能与龙虾对话
- **角色权限**：基于角色的访问控制
- **审计日志**：记录所有敏感操作
- **动态授权**：根据上下文判断权限

就像王总最后总结的："好的沟通管理让龙虾成为了真正可控、可信的企业助手，而不是一个不受控的黑盒。"

配置好权限管理，让龙虾在安全的边界内为你服务吧！
