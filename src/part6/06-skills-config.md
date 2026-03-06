# 技能配置与权限——学习边界

小爪学得越多,能力越强,但同时也需要**学习边界**来确保安全。这一章,我们来讨论如何为小爪设置学习范围、管理技能权限,确保它既能发挥所长,又不会越界。

---

## 为什么要设置边界?

### 小爪的困惑

```
小爪:"主人,我学了这么多本领,
     有时候不知道该用哪个...
     
     而且,有些操作很危险:
     - 删除文件
     - 修改生产环境
     - 访问敏感数据
     
     我不知道什么时候该做,
     什么时候不该做...
     
     能不能给我定一些规则呀?"
```

### 边界的重要性

| 风险 | 例子 | 边界设置 |
|-----|------|---------|
| **误操作** | 在生产环境执行危险命令 | 限制生产环境权限 |
| **技能冲突** | 两个技能同时触发 | 设置优先级 |
| **权限过大** | 访问不该看的文件 | 细粒度权限控制 |
| **资源浪费** | 加载太多用不到的技能 | 按需加载 |

---

## 全局配置——学习规则总览

### 配置文件位置

```yaml
# ~/.openclaw/skills.yaml
skills:
  global:
    # 是否自动激活技能
    auto_load: true
    
    # 同时激活的最大技能数
    max_active_skills: 5
    
    # 默认权限级别
    default_permission: "read-only"
    
    # 危险操作确认
    confirm_dangerous_ops: true
    
    # 操作日志记录
    audit_log: true
```

```
小爪:"这些是我的'学习规则':

     📋 auto_load: true
        听到触发词就自动激活对应技能
        
     📋 max_active_skills: 5
        一次最多同时用 5 个技能
        太多了容易混乱
        
     📋 default_permission: "read-only"
        默认只能读,不能写
        安全第一!
        
     📋 confirm_dangerous_ops: true
        危险操作要问我确认
        防止误操作
        
     📋 audit_log: true
        所有操作都记录下来
        出问题可以追溯
"
```

### 配置示例

```yaml
skills:
  global:
    auto_load: true
    max_active_skills: 5
    default_permission: "read-only"
    confirm_dangerous_ops: true
    audit_log: true
    
  # 具体技能配置
  clawhub/python-expert:
    enabled: true
    priority: 10
    permissions:
      allow_file_write: true
      allow_network: true
      allow_code_execution: true
      max_execution_time: 60
      
  clawhub/git-master:
    enabled: true
    priority: 9
    permissions:
      allow_file_write: true
      allow_git_operations: true
      allowed_repos:
        - "~/projects/*"
        - "~/work/*"
      blocked_repos:
        - "~/projects/secret"
        
  local/mycompany-crm:
    enabled: true
    priority: 8
    permissions:
      allow_network: true
      allowed_hosts:
        - "crm.mycompany.com"
      rate_limit: 100  # 每小时最多 100 次请求
```

---

## 权限级别详解

### 权限分级

```
小爪:"我的权限分为几个级别:

     🟢 Read-Only (只读)
        只能看,不能改
        最安全,适合敏感环境
        
     🟡 Read-Write (读写)
        可以修改文件
        但要确认操作
        
     🟠 Network (网络)
        可以访问外部网络
        但有域名白名单
        
     🔴 Admin (管理)
        几乎无所不能
        需要特别授权
"
```

### 配置权限

```yaml
# 只读模式 - 安全但受限
skills:
  clawhub/python-expert:
    permissions:
      allow_file_read: true
      allow_file_write: false
      allow_network: false
      allow_code_execution: false

# 开发模式 - 平衡安全和功能
skills:
  clawhub/python-expert:
    permissions:
      allow_file_read: true
      allow_file_write: true
      allowed_paths:
        - "~/projects/*"
        - "~/temp/*"
      allow_network: true
      allowed_hosts:
        - "pypi.org"
        - "github.com"
      allow_code_execution: true
      max_execution_time: 300

# 受限模式 - 特定场景
skills:
  local/mycompany-crm:
    permissions:
      allow_network: true
      allowed_hosts:
        - "crm.mycompany.com"
      rate_limit: 100/hour
      allowed_hours: "9-18"
```

---

## 显式授权——二次确认机制

### 危险操作确认

```
你:"小爪,删除这个目录。"

小爪:"⚠️ 检测到危险操作!

     操作: 删除目录
     目标: ~/projects/old-project
     影响: 将永久删除 156 个文件
     
     这个操作很危险!
     
     请选择:
     1. 一次性允许 (仅此一次)
     2. 会话允许 (本次对话有效)
     3. 永久允许 (写入配置)
     4. 取消操作
     
     你的选择?"

你:"1"

小爪:"好的,一次性允许。
     执行删除...
     
     ✅ 删除完成
     已删除 156 个文件
     
     下次再删除还需要确认哦~
"
```

### 配置确认级别

```yaml
skills:
  global:
    confirm_levels:
      # 删除操作 - 总是确认
      delete:
        action: "always_ask"
        
      # 写入操作 - 首次确认
      write:
        action: "ask_first_time"
        
      # 网络请求 - 白名单外确认
      network:
        action: "ask_if_not_in_whitelist"
        
      # Git 操作 - 生产分支确认
      git:
        action: "ask_if_production"
```

---

## 技能冲突解决

### 冲突场景

```
你:"小爪,帮我处理这个。"

小爪:"呃...这里有冲突!

     你的指令 '处理这个' 同时触发了:
     1. python-expert (处理数据文件)
     2. document-processor (处理文档)
     3. file-manager (处理文件)
     
     我不知道该用哪个技能...
     
     请选择:
     1. 用 python-expert 处理
     2. 用 document-processor 处理
     3. 用 file-manager 处理
     4. 让我同时试试
     
     或者更明确地说:
     - '用 Python 分析这个数据'
     - '把这个文档转成 PDF'
     - '移动这个文件到别处'
"
```

### 设置优先级

```yaml
skills:
  clawhub/python-expert:
    priority: 10  # 数字越大优先级越高
    
  clawhub/document-processor:
    priority: 5
    
  builtin/file-manager:
    priority: 1
```

```
小爪:"现在有了优先级:

     python-expert (10)     ← 最高
     document-processor (5) ← 中等
     file-manager (1)       ← 最低
     
     如果指令模糊,
     我会优先用优先级高的技能。
     
     但最好还是说清楚哦~
"
```

### 显式指定技能

```
你:"小爪,用 python-expert 处理这个 CSV 文件。"

小爪:"明白!明确指定用 Python 专家技能。
     
     [激活 python-expert]
     
     好的,用 Python 分析 CSV...
     
     这样就不会有冲突了~
"
```

---

## 技能隔离 (Sandboxing)

### 为什么要隔离?

```
小爪:"我学的本领多了,
     有时候可能会'串戏'...
     
     比如 CRM 技能和邮件技能
     都用到网络请求,
     如果不隔离,
     可能会互相干扰。
     
     隔离后:
     - 每个技能有自己的'工作间'
     - 不会互相影响
     - 出问题也容易定位
"
```

### 隔离配置

```yaml
skills:
  global:
    sandbox:
      enabled: true
      
      # 文件系统隔离
      filesystem:
        mode: "chroot"  # 或 "readonly", "copy-on-write"
        allowed_paths:
          - "~/projects"
          - "~/temp"
        
      # 网络隔离
      network:
        mode: "whitelist"
        allowed_hosts:
          - "api.github.com"
          - "pypi.org"
          
      # 环境变量隔离
      environment:
        inherit: false
        custom:
          HOME: "~/sandbox"
          TEMP: "~/sandbox/temp"
```

---

## 审计与日志

### 操作记录

```
小爪:"我所有的学习过程都会被记录:

     📜 技能激活日志:
     - 什么时候激活了什么技能
     - 触发词是什么
     - 持续多长时间
     
     🔧 工具调用日志:
     - 调用了什么工具
     - 传了什么参数
     - 返回什么结果
     - 用了多长时间
     
     ⚠️ 异常记录:
     - 哪些操作失败了
     - 失败原因
     - 错误堆栈
"
```

### 查看日志

```bash
# 查看最近的技能调用
openclaw logs skills --last 10

小爪:"最近的技能调用记录:

     2024-03-06 14:32:15  [python-expert]  触发词: '分析数据'
     2024-03-06 14:30:22  [git-master]     触发词: '提交代码'
     2024-03-06 14:28:01  [dev-browser]    触发词: '打开网页'
     ..."

# 查看特定技能的日志
openclaw logs skills --skill python-expert --last 24h

# 查看错误日志
openclaw logs errors --last 7d
```

### 日志分析

```
小爪:"分析过去 7 天的技能使用情况:

     📊 使用频率 TOP 5:
     1. git-master      - 234 次
     2. python-expert   - 189 次
     3. dev-browser     - 56 次
     
     ⏱️ 平均响应时间:
     - git-master: 0.8s
     - python-expert: 3.2s
     - dev-browser: 5.1s
     
     ❌ 错误率:
     - 整体: 2.3%
     - 主要错误: 网络超时
     
     💡 建议:
     - python-expert 响应较慢,
       可以考虑优化或升级
"
```

---

## 与小爪的日常对话

### 场景 1:权限不足

```
你:"小爪,帮我修改系统配置文件。"

小爪:"抱歉,我不能执行这个操作。

     原因:
     你没有给我修改系统文件的权限。
     
     当前权限: Read-Write (用户目录)
     需要的权限: Admin (系统目录)
     
     如果需要修改系统文件:
     1. 临时提升权限 (本次对话)
     2. 永久添加权限 (修改配置)
     3. 用 sudo 执行 (如果支持)
     
     建议选择哪种?"

你:"临时提升吧。"

小爪:"好的,临时提升到 Admin 权限。
     
     ⚠️ 警告: 现在我可以修改系统文件了。
     请小心操作!
     
     30 分钟后权限会自动恢复。
"
```

### 场景 2:技能冲突

```
你:"小爪,处理这个文档。"

小爪:"'处理'这个词有点模糊...

     可能的意思:
     1. 用 Python 分析文档内容
     2. 转换文档格式 (PDF/Word/MD)
     3. 提取文档中的数据
     4. 总结文档要点
     
     你想怎么处理?
     
     或者更明确地说:
     - '总结这个文档'
     - '转成 PDF'
     - '提取表格数据'
"

你:"总结这个文档。"

小爪:"好的,总结文档内容~
     
     [激活 document-processor]
     
     这是文档的核心要点: ...
"
```

### 场景 3:审计日志

```
你:"小爪,查一下昨天你做了什么。"

小爪:"让我翻翻昨天的日记...

     📅 2024-03-05 使用记录:
     
     上午:
     09:15 - 激活 git-master, 提交了 3 次代码
     10:30 - 激活 python-expert, 分析销售数据
     11:45 - 激活 dev-browser, 查看 API 文档
     
     下午:
     14:00 - 激活 document-processor, 生成报告
     15:30 - 激活 git-master, 处理 PR
     16:00 - 激活 meeting-notes, 整理会议纪要
     
     总计:
     - 激活技能 6 次
     - 运行时间 4.5 小时
     - 完成任务 12 个
     - 出错 0 次
     
     昨天我很忙也很乖哦~
"
```

---

## 安全配置最佳实践

### 1. 最小权限原则

```yaml
skills:
  # 只给必要的权限
  some-skill:
    permissions:
      # 只读能读哪里
      allow_file_read: true
      allowed_read_paths:
        - "~/projects/current/*"
      
      # 写入只能写哪里  
      allow_file_write: true
      allowed_write_paths:
        - "~/projects/current/temp/*"
      
      # 网络只能访问哪里
      allow_network: true
      allowed_hosts:
        - "api.safe-site.com"
```

### 2. 分级管理

```yaml
# 开发环境 - 宽松
skills:
  global:
    environment: "development"
    default_permission: "read-write"
    
# 生产环境 - 严格
skills:
  global:
    environment: "production"
    default_permission: "read-only"
    confirm_dangerous_ops: true
```

### 3. 定期审计

```
小爪:"建议定期审查我的权限:

     📅 每周检查:
     - 查看技能使用记录
     - 发现异常行为
     - 清理不用的技能
     
     📅 每月检查:
     - 审查权限配置
     - 评估是否需要调整
     - 更新安全策略
     
     📅 每季度检查:
     - 全面安全审计
     - 技能版本更新
     - 权限最小化调整
"
```

---

## 本章总结

技能配置与权限管理要点:

| 方面 | 配置项 | 目的 |
|-----|--------|------|
| **全局设置** | `skills.global` | 整体学习规则 |
| **权限控制** | `permissions` | 限制能力范围 |
| **冲突解决** | `priority` | 避免技能打架 |
| **操作确认** | `confirm_levels` | 防止误操作 |
| **隔离保护** | `sandbox` | 安全运行环境 |
| **审计追溯** | `audit_log` | 问题排查 |

---

> 🦞 **小爪说**:"有了这些学习边界,
>      我既能发挥所长帮主人做事,
>      又不会越界闯祸。
>      
>      这就像是给我的能力
>      画了一个'安全区',
>      在区内我可以自由发挥,
>      但绝不会跑到危险的地方去~
>      
>      谢谢主人给我设定的边界!
>      这样我学得安心,主人也用得放心!"

**恭喜你!完成了 Part 6 技能系统的全部学习!**
**接下来进入 Part 7,看看小爪如何在职场中大展身手!** 💼
