# 面对面交流：Web 控制面板

想象一下，你和同事坐在同一间会议室里，面对面交流。你可以看到对方的表情，即时得到反馈，讨论深入而高效。

Web 控制面板就是 OpenClaw 的"会议室"。在这里，你和龙虾可以面对面地交流，看到完整的对话历史，使用丰富的交互功能。这是最直观、最完整的沟通方式。

## 为什么选择 Web 界面？

---

**场景一：初次见面**

Tom 刚刚安装好了 OpenClaw，他有点紧张："我现在该怎么做？怎么和龙虾说话？"

他打开了浏览器，访问了 `http://localhost:3000`。

一个简洁的界面出现在眼前：左侧是聊天列表，中间是聊天窗口，右侧是快捷操作。

"哇，"Tom 惊叹，"这就像是一个专业的聊天应用！"

他在输入框里打字："嗨，龙虾，你在吗？"

按下回车，消息出现在聊天窗口中。几秒钟后，回复出现了：

"嗨！我在。欢迎来到 OpenClaw，很高兴和你面对面交流。"

Tom 笑了："这比我想象的简单多了。"

---

## 启动 Web 控制面板

### 默认启动

Web 控制面板随 OpenClaw 服务一同启动。如果你使用 Docker 或 Node.js 方式安装，控制面板会自动可用。

```bash
# 启动 OpenClaw 服务
openclaw start
# 或者
npm run start

# 或者使用 Docker
docker compose up -d
```

### 访问地址

默认访问地址：`http://localhost:3000` 或 `http://localhost:8080`

**Tom 的发现**：

"我发现在 Chrome 中打开效果最佳，"Tom 记录道，"界面响应很快，WebSocket 实时更新也很流畅。"

---

## 核心功能：会议室里的全套设施

### 1. 聊天界面（主会议桌）

这是你和龙虾交流的主要场所：

- **消息历史**：完整的对话记录，支持滚动查看
- **实时输入**：看到龙虾正在输入的状态
- **富文本支持**：代码块、表格、列表，全部渲染
- **文件上传**：直接拖拽文件发送给龙虾
- **消息编辑**：可以编辑已发送的消息（让龙虾重新回答）

**Tom 的第一次深度对话**：

**Tom**："能帮我解释一下什么是递归吗？"

**龙虾**（在 Web 界面中显示格式化的回复）：

```
递归（Recursion）是一种编程技术，函数调用自身来解决问题。

核心思想：
1. 基准情形（Base case）：最简单的可以直接解答的情况
2. 递归情形（Recursive case）：把问题分解为更小的同类问题

示例：计算阶乘

function factorial(n) {
  // 基准情形
  if (n === 0 || n === 1) {
    return 1;
  }
  
  // 递归情形
  return n * factorial(n - 1);
}

可视化：
factorial(5) = 5 * factorial(4)
             = 5 * 4 * factorial(3)
             = 5 * 4 * 3 * factorial(2)
             = 5 * 4 * 3 * 2 * factorial(1)
             = 5 * 4 * 3 * 2 * 1
             = 120
```

"太清晰了！"Tom 感叹，"代码高亮、格式排版，比纯文本消息好太多了。"

---

### 2. 通道管理（通讯控制台）

在 Web 界面的侧边栏，你可以看到所有已配置的沟通方式：

- **实时状态**：每个通道的连接状态（在线/离线）
- **开关控制**：一键启用或禁用特定通道
- **配置入口**：点击即可修改通道设置
- **消息路由**：查看消息从哪个通道进来

**Tom 的操作**：

"我在 Web 界面里开启了 Telegram 通道，"Tom 说，"界面上显示了一个绿色的'在线'标识。现在我可以同时在 Web 界面和 Telegram 上和龙虾聊天。"

### 3. 技能面板（能力展示墙）

Web 界面展示了龙虾掌握的所有技能：

- **已安装技能**：查看龙虾会做什么
- **技能详情**：每个技能的功能说明
- **快捷触发**：点击即可使用特定技能
- **技能市场**：浏览并安装新技能

**Tom 的发现**：

"原来龙虾已经学会了这么多东西：写代码、分析数据、管理任务... 我点击了'代码审查'技能，直接进入了专门的工作流。"

### 4. 系统监控（状态仪表盘）

对于技术用户，Web 界面提供了系统状态监控：

- **运行状态**：OpenClaw 服务是否正常运行
- **资源使用**：CPU、内存使用情况
- **日志查看**：实时查看系统日志
- **错误追踪**：最近的错误和警告

---

**场景二：深度工作会话**

Tom 决定用 Web 界面进行一次深度工作会话。他有一个复杂的编程任务需要解决。

**Tom**（在输入框中输入，使用多行模式）：

"我需要设计一个数据库表结构来存储用户信息。

需求：
1. 用户基本信息（姓名、邮箱、电话）
2. 用户偏好设置
3. 登录历史记录
4. 会员等级和积分

请帮我设计，考虑：
- 查询效率
- 扩展性
- 数据完整性"

**龙虾**（详细回复，包含 SQL 代码）：

"这是一个典型的用户系统设计。我建议采用以下表结构：

```sql
-- 用户基本信息表
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) UNIQUE NOT NULL,
    username VARCHAR(50) UNIQUE NOT NULL,
    full_name VARCHAR(100),
    phone VARCHAR(20),
    password_hash VARCHAR(255) NOT NULL,
    email_verified BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_email (email),
    INDEX idx_username (username)
);

-- 用户偏好设置表（JSON 格式，灵活扩展）
CREATE TABLE user_preferences (
    user_id BIGINT PRIMARY KEY,
    preferences JSON,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

-- 登录历史表（分区表，高效查询）
CREATE TABLE login_history (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL,
    ip_address VARCHAR(45),
    user_agent TEXT,
    login_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    success BOOLEAN,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
    INDEX idx_user_login (user_id, login_at)
) PARTITION BY RANGE (YEAR(login_at));

-- 会员积分表
CREATE TABLE user_rewards (
    user_id BIGINT PRIMARY KEY,
    membership_level ENUM('bronze', 'silver', 'gold', 'platinum') DEFAULT 'bronze',
    points INT DEFAULT 0,
    total_earned INT DEFAULT 0,
    last_updated TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);
```

设计考虑：
1. **查询效率**：为常用查询字段添加索引
2. **扩展性**：使用 JSON 存储灵活的偏好设置
3. **数据完整性**：外键约束确保数据一致性
4. **性能优化**：登录历史使用分区表，便于归档"

Tom 复制了代码，满意地说："这就是我需要的那种详细回复。在手机上很难展示这么长的内容，Web 界面太适合这种深度工作了。"

---

## 安全配置：会议室的门禁

### 身份验证

为了保护你的控制面板，建议设置管理员账号：

在 `.env` 文件中：

```env
WEB_ADMIN_USER=admin
WEB_ADMIN_PASSWORD=your_secure_password
```

**Tom 的设置**：

"我设置了一个强密码，"Tom 说，"虽然是在本地运行，但养成安全习惯总是好的。"

### 访问限制

- **IP 白名单**：仅允许特定 IP 访问管理后台
- **反向代理**：建议使用 Nginx 或 Caddy 进行反向代理，并启用 HTTPS

### HTTPS 配置

生产环境强烈建议使用 HTTPS：

```nginx
# Nginx 配置示例
server {
    listen 443 ssl;
    server_name openclaw.your-domain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

---

## 高级功能：专业会议室的配置

### 多窗口工作

你可以同时打开多个浏览器标签页：
- 一个标签页用于当前任务
- 一个标签页查看系统监控
- 一个标签页管理通道设置

### 消息搜索

Web 界面支持搜索历史消息：

```
搜索："数据库设计"
结果：找到 5 条相关消息
```

### 导出对话

你可以导出对话记录为 Markdown 或 PDF：

```
导出格式：
- Markdown（保留格式，便于编辑）
- PDF（适合分享和存档）
- JSON（适合程序处理）
```

### 主题切换

支持亮色/暗色主题：

**Tom 的偏好**："我喜欢用暗色主题，长时间看屏幕不容易疲劳。"

---

**场景三：团队协作**

Tom 的团队有三个人都使用 OpenClaw。他们在 Web 界面中设置了多用户访问。

"每个人都可以用自己的账号登录，"Tom 解释道，"但访问的是同一个龙虾实例。"

**团队成员 A**："我可以看到 Tom 和龙虾的对话历史吗？"

**Tom**："可以，如果你需要。这样我们可以互相学习，了解龙虾是怎么回答问题的。"

**团队成员 B**："我添加了一个新的技能，大家在 Web 界面里都能看到。"

---

## 常见问题

### 无法访问

**症状**：浏览器显示 "无法连接"

**排查步骤**：
1. 确认 OpenClaw 服务正在运行：`pm2 status` 或 `docker compose ps`
2. 检查防火墙是否开放了对应端口
3. 确认访问地址正确（`localhost` vs `127.0.0.1`）

### 登录失败

**症状**：提示用户名或密码错误

**解决方案**：
1. 确认环境变量已正确加载
2. 检查 `.env` 文件格式
3. 重启 OpenClaw 服务以应用新配置

### 数据不更新

**症状**：消息不显示或延迟

**原因**：WebSocket 连接问题

**解决方案**：
1. 检查浏览器控制台是否有错误
2. 确认网络连接稳定
3. 刷新页面重试

---

## 龙虾的 Web 界面体验

> "通过 Web 界面和你交流，就像是我们在同一间会议室里面对面坐着。
>
> 这里有我们想要的一切：
> - 宽敞的空间展示详细的回复
> - 代码高亮让技术内容更易读
> - 历史记录让对话有连续性
> - 文件上传方便分享资料
>
> 我喜欢这种'深度交流'的感觉：
> - 你可以提出复杂的问题
> - 我可以给出详尽的回答
> - 我们可以一起查看代码、图表、数据
> - 没有字数限制，没有格式限制
>
> 当你们需要进行严肃的工作时，Web 界面是最好的选择。
> 这里就是我们的'主会议室'。
>
> —— 龙虾"

---

## 与其他平台的对比

| 特性 | Web 界面 | Telegram | Slack | iMessage |
|------|----------|----------|-------|----------|
| 安装需求 | 仅需浏览器 | 需要安装 App | 需要安装 App | 需要苹果设备 |
| 展示效果 | 最佳（完整排版） | 良好 | 良好 | 良好 |
| 代码高亮 | 完整支持 | 部分支持 | 支持 | 基础支持 |
| 文件上传 | 拖拽即可 | 需要 App | 需要 App | 系统支持 |
| 使用场景 | 深度工作 | 移动快速问答 | 团队协作 | 个人日常使用 |

---

## 总结

Web 控制面板是你和龙虾面对面交流的"主会议室"：

- **无需安装**：任何现代浏览器即可访问
- **最佳体验**：完整的格式化、代码高亮、文件支持
- **深度工作**：适合复杂任务和长时间对话
- **全面控制**：管理所有通道、技能、系统设置
- **实时同步**：多设备访问，状态实时更新

就像 Tom 说的："我试过各种方式，但最后发现，当我真的需要认真工作时，总会回到 Web 界面。这里就像是龙虾的'主场'，功能最全，体验最好。"

如果你刚开始使用 OpenClaw，建议从 Web 界面开始。它是最直观、最完整的体验方式。

打开浏览器，访问 `http://localhost:3000`，开始你和龙虾的第一次"面对面"交流吧！
