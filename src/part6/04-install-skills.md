# 安装与管理技能——教小爪新本领

选好了课程,接下来就是让小爪"入学学习"了。这一章,我们来看看如何教小爪掌握新技能,以及如何管理它已学会的本领。

---

## 入学流程——安装技能

### 小爪的第一堂课

想象一下这个场景:

```
你:"小爪,我选好了!咱们学这个 python-expert 课程。"

小爪:"好耶!我终于要学 Python 了!
     
     让我准备一下...
     [背起小书包]
     
     走,去学校报名!"

[来到 ClawHub 学校门口]

小爪:"老师,我要报名 Python 专家课程!"

ClawHub:"好的,请确认课程信息:
        - 课程: Python 专家
        - 版本: 3.2.1
        - 大小: 2.5MB
        - 预计学习时间: 立即完成
        
        确认报名吗?(y/n)"

小爪:"确认!"

ClawHub:"报名成功!正在传输课程资料..."

[进度条: 10%... 50%... 100%]

小爪:"[接收知识中...]
     [理解课程大纲...]
     [练习示例代码...]
     
     叮咚! 🎉
     我学会 Python 专家技能啦!
     
     现在我可以:
     ✓ 编写 Python 脚本
     ✓ 处理数据分析
     ✓ 开发 Web 应用
     ✓ 自动化任务
     
     主人,快考考我!"
```

### 从 ClawHub 安装

实际的命令很简单:

```bash
# 安装特定技能
openclaw skills install clawhub/python-expert
```

小爪会向你汇报整个过程:
```
小爪:"开始安装 python-expert...

     📥 下载课程包... 完成 (2.5MB)
     📦 解压缩... 完成
     📋 验证课程完整性... 通过
     🧠 学习课程内容... 完成
     🔧 配置实验器材... 完成
     
     ✅ 安装成功!
     
     版本: 3.2.1
     安装位置: ~/.openclaw/workspace/skills/python-expert
     
     试试对我说:'小爪,写个 Python 脚本'
"
```

### 安装特定版本

有时候你需要学某个特定版本的课程:

```bash
# 安装 1.2.0 版本
openclaw skills install clawhub/python-expert@1.2.0
```

```
小爪:"安装指定版本 1.2.0...

     ⚠️ 注意: 这不是最新版
     最新版是 3.2.1
     
     为什么学旧版本?
     - 兼容旧项目?
     - 特定需求?
     
     不管怎样,1.2.0 版本的内容是:
     - Python 基础(和最新版一样)
     - 但缺少 asyncio 内容
     - 数据分析部分较旧
     
     确定安装吗?"

你:"确定,我们的项目用的就是旧版。"

小爪:"好的,尊重你的选择!
     [安装中...]
     安装完成!
"
```

### 从本地安装

如果你自己编写了教材,可以直接教给小爪:

```bash
openclaw skills install ./path/to/my-skill
```

```
小爪:"从本地安装技能...

     📖 读取本地教材... 完成
     🔍 检查教材格式... 通过
     🧠 学习课程内容... 完成
     
     ✅ 这是主人亲自编写的教材!
     我一定好好学习!
     
     教材内容:
     - 公司名称: XXX 科技
     - 适用场景: 内部系统操作
     - 触发词: internal-xxx
     
     我学会啦!
"
```

### 从 Git 仓库安装

有些课程在 GitHub 上:

```bash
openclaw skills install https://github.com/user/repo-skill.git
```

```
小爪:"从 Git 仓库安装...

     🌐 克隆仓库... 完成
     📋 检出最新版本... main 分支
     🔍 验证技能格式... 通过
     🧠 学习课程内容... 完成
     
     ✅ 从源码安装成功!
     
     源码版本可能包含最新功能,
     但也可能有不稳定的内容。
     生产环境建议使用稳定版哦!
"
```

---

## 查看已学技能

### 列出所有技能

```bash
openclaw skills list
```

小爪向你汇报它的"学历":
```
小爪:"主人,我已经学会了这些本领:

     🎓 已掌握技能 (6个):
     
     ┌─────────────────┬─────────┬──────────┬────────┐
     │ 技能名称         │ 版本    │ 来源     │ 状态   │
     ├─────────────────┼─────────┼──────────┼────────┤
     │ git-master      │ 2.1.0   │ 内置     │ ✅ 启用 │
     │ dev-browser     │ 1.5.2   │ 内置     │ ✅ 启用 │
     │ frontend-ui-ux  │ 1.8.0   │ 内置     │ ✅ 启用 │
     │ playwright      │ 1.3.1   │ 内置     │ ✅ 启用 │
     │ python-expert   │ 3.2.1   │ ClawHub  │ ✅ 启用 │
     │ docker-master   │ 2.0.0   │ ClawHub  │ ⚠️ 过期 │
     └─────────────────┴─────────┴──────────┴────────┘
     
     💡 提示: docker-master 有新版本 2.1.0
        建议更新: openclaw skills update docker-master
"
```

### 查看技能详情

```bash
openclaw skills info python-expert
```

```
小爪:"python-expert 技能详情:

     📊 基本信息:
     - 名称: Python 专家
     - 版本: 3.2.1
     - 安装时间: 2024-03-01
     - 来源: clawhub/python-expert
     
     📚 课程内容:
     - Python 基础语法
     - 面向对象编程
     - 常用标准库
     - 第三方库生态
     - 性能优化
     
     🎯 触发词:
     - python
     - 写个脚本
     - 数据分析
     - 数据处理
     
     🛠️ 依赖工具:
     - python-interpreter
     - pip-package-manager
     - file-manager
     
     📈 使用统计:
     - 本月调用: 156 次
     - 平均响应时间: 2.3s
     - 成功率: 99.2%
     
     需要我演示一下这个技能吗?"
```

---

## 技能升级——更新

### 为什么要更新?

```
小爪:"主人,有好消息!
     我的几门课程有新版本了:
     
     🔄 可更新技能:
     
     1. docker-master
        当前: 2.0.0 → 最新: 2.1.0
        更新内容: 支持 Docker Compose v2
        
     2. python-expert
        当前: 3.2.1 → 最新: 3.3.0
        更新内容: 新增 asyncio 最佳实践
        
     更新后我能掌握更多本领哦!
     要更新吗?"
```

### 更新单个技能

```bash
openclaw skills update clawhub/python-expert
```

```
小爪:"更新 python-expert...

     📥 下载新版本 3.3.0... 完成
     📝 查看更新日志...
        - 新增: asyncio 章节
        - 优化: pandas 数据处理
        - 修复: 若干示例错误
     🧠 学习新内容... 完成
     🔄 迁移旧知识... 完成
     
     ✅ 更新成功!
     
     我学会了 asyncio!
     现在我可以帮你写异步代码了!
     
     试试:'小爪,写个异步爬虫'
"
```

### 更新所有技能

```bash
openclaw skills update
```

```
小爪:"批量更新所有技能...

     📋 发现 3 个可更新技能:
     
     [1/3] 更新 docker-master...
           2.0.0 → 2.1.0 ✓
           
     [2/3] 更新 python-expert...
           3.2.1 → 3.3.0 ✓
           
     [3/3] 更新 notion-helper...
           1.1.0 → 1.1.2 ✓
     
     ✅ 全部更新完成!
     
     📚 新增本领:
     - Docker Compose v2 支持
     - asyncio 异步编程
     - Notion 数据库 API
     
     我变得更聪明啦! 🎉
"
```

---

## 技能遗忘——卸载

### 为什么要卸载?

```
你:"小爪,那个旧技能我们用不上了,忘了吧。"

小爪:"遗忘技能...让我确认一下:

     要卸载的技能: old-framework
     版本: 1.0.0
     
     卸载后:
     ✓ 释放磁盘空间 (500KB)
     ✓ 减少技能冲突
     ✗ 再也无法使用这个技能
     
     确定要遗忘吗?(y/n)"

你:"确定。"

小爪:"好的...正在遗忘...
     
     [删除知识库...]
     [清理配置文件...]
     [移除触发词...]
     
     ✅ 已遗忘 old-framework
     
     告别,旧知识!
     空间留出来学新技能~"
```

### 卸载命令

```bash
openclaw skills uninstall clawhub/old-framework
```

### 安全卸载

```
小爪:"等等!
     
     ⚠️ 检测到这个技能被其他技能依赖:
     - new-framework 依赖 old-framework
     
     如果卸载 old-framework,
     new-framework 可能无法正常工作。
     
     建议:
     1. 先卸载 new-framework
     2. 或者同时更新两个技能
     
     你确定继续吗?"

你:"先不卸载了。"

小爪:"明智的选择!
     依赖关系复杂时,
     建议一起处理~
"
```

---

## 依赖管理

### 自动处理依赖

有些课程需要先修课:

```
小爪:"安装 machine-learning-pro...

     📋 检查依赖...
     
     发现依赖:
     - python-expert (✓ 已安装)
     - numpy-wizard (✗ 未安装)
     - pandas-pro (✗ 未安装)
     
     这些是先修课,必须先学会它们
     才能理解机器学习的内容。
     
     自动安装依赖吗?(y/n)"

你:"是。"

小爪:"好的,先学先修课...
     
     [1/2] 学习 numpy-wizard... ✓
     [2/2] 学习 pandas-pro... ✓
     
     先修课完成!
     现在学习主课程...
     
     ✅ machine-learning-pro 安装成功!
     
     我已经成为机器学习专家了!
"
```

### 查看依赖树

```bash
openclaw skills deps python-expert
```

```
小爪:"python-expert 的依赖关系:

     python-expert
     ├─ python-interpreter (内置)
     ├─ pip-package-manager (内置)
     └─ file-manager (内置)
     
     这个技能没有外部依赖,
     很干净!
     
     再看看复杂的:
"

openclaw skills deps machine-learning-pro

小爪:"machine-learning-pro 的依赖关系:

     machine-learning-pro
     ├─ python-expert
     │  ├─ python-interpreter
     │  ├─ pip-package-manager
     │  └─ file-manager
     ├─ numpy-wizard
     │  └─ python-expert
     ├─ pandas-pro
     │  └─ python-expert
     └─ sklearn-expert
        ├─ python-expert
        └─ numpy-wizard
     
     哇,好大的家族!
     依赖很多,但都已经安装好了~
"
```

---

## 版本控制

### 查看可用版本

```bash
openclaw skills versions python-expert
```

```
小爪:"python-expert 的所有版本:

     📚 版本历史:
     
     3.3.0 (latest) - 当前最新
       发布: 2024-03-01
       更新: 新增 asyncio
     
     3.2.1 (current) - 你正在用
       发布: 2024-01-15
       
     3.2.0
       发布: 2023-12-01
       更新: 优化性能
     
     3.1.0
       发布: 2023-10-15
       
     2.0.0
       发布: 2023-06-01
       重大更新: 重构架构
     
     1.0.0
       发布: 2023-01-01
       初始版本

     要切换到其他版本吗?"
```

### 切换版本

```bash
openclaw skills switch clawhub/python-expert 2.0.0
```

```
小爪:"切换到版本 2.0.0...

     ⚠️ 警告: 这是降级!
     当前: 3.2.1 → 目标: 2.0.0
     
     降级会失去:
     - asyncio 支持
     - 性能优化
     - 若干新功能
     
     通常不建议降级,
     除非有特殊兼容需求。
     
     确定吗?(y/n)"

你:"确定,我们的旧项目需要这个版本。"

小爪:"好的,尊重你的选择。
     
     [回退中...]
     
     ✅ 已切换到 2.0.0
     
     注意: 部分新功能已不可用。
     完成旧项目后建议升级回来~
"
```

---

## 技能缓存管理

### 为什么需要缓存?

```
小爪:"主人,我下载的课程包都保存在本地缓存里,
     这样下次安装就不用重新下载了。
     
     但缓存越来越多,占用空间...
     
     当前缓存大小: 156MB
     缓存的技能包: 23 个
     
     有些旧版本可能用不到了,
     要清理一下吗?"
```

### 清理缓存

```bash
openclaw skills cache clean
```

```
小爪:"清理技能缓存...

     🧹 扫描缓存目录...
     
     发现可清理项:
     - 旧版本安装包 (3个, 45MB)
     - 失败的下载残留 (2个, 12MB)
     - 临时解压文件 (5个, 23MB)
     
     总计可释放: 80MB
     
     清理后不影响已安装技能,
     只是删除安装包原件。
     
     清理吗?(y/n)"

你:"清理。"

小爪:"[清理中...]
     
     ✅ 清理完成!
     释放了 80MB 空间。
     
     缓存现在: 76MB
     清爽多了~
"
```

---

## 与小爪的日常对话

### 场景 1:安装新课程

```
你:"小爪,我想让你学一下数据库操作。"

小爪:"数据库?有很多相关课程!

     让我搜索一下...
     
     找到:
     1. sql-expert      - SQL 通用技能
     2. mysql-master    - MySQL 专用
     3. postgres-pro    - PostgreSQL
     4. mongodb-wizard  - MongoDB
     
     你用什么数据库?"

你:"我们用 PostgreSQL。"

小爪:"那就学 postgres-pro!
     这是专门为 PostgreSQL 设计的课程。
     
     我现在去学?"

你:"去吧。"

小爪:"[兴奋地去学习]
     
     [5分钟后]
     
     学会啦!
     现在我可以:
     - 写复杂的 SQL 查询
     - 优化查询性能
     - 管理数据库连接
     - 处理事务和锁
     
     试试:'小爪,帮我写个查询统计用户数据'
"
```

### 场景 2:处理更新

```
小爪:"主人,有几个课程更新啦!

     1. python-expert 3.3.0
        新增 asyncio 内容
        
     2. docker-master 2.1.0
        支持 Compose v2
        
     要不要更新?"

你:"更新吧。"

小爪:"好的!开始更新...

     [更新中,显示进度]
     
     ✅ 全部更新完成!
     
     我学会 asyncio 了!
     这是示例:
     
     ```python
     import asyncio
     
     async def fetch_data():
         # 异步操作
         pass
     ```
     
     要我帮你写异步代码吗?"
```

### 场景 3:解决冲突

```
你:"小爪,安装这个技能报错。"

小爪:"让我看看错误信息...
     
     错误: 技能冲突
     
     问题: 你想安装的 'new-git' 技能
          和已有的 'git-master' 技能
          有相同的触发词: 'git'
     
     解决方法:
     1. 卸载旧技能,安装新技能
     2. 修改触发词避免冲突
     3. 保留旧的,不装新的
     
     建议:
     git-master 是官方认证,
     功能更全,建议保留它。
     
     要不不装 new-git 了?"

你:"那就不装了。"

小爪:"明智的选择!
     git-master 已经足够强大~
"
```

---

## 本章总结

| 命令 | 功能 | 小爪的说法 |
|-----|------|-----------|
| `skills install` | 安装技能 | "报名新课程" |
| `skills list` | 列出技能 | "汇报已学本领" |
| `skills update` | 更新技能 | "进修升级版课程" |
| `skills uninstall` | 卸载技能 | "遗忘旧知识" |
| `skills info` | 查看详情 | "展示技能详情" |
| `skills versions` | 查看版本 | "查看课程历史版本" |
| `skills switch` | 切换版本 | "学旧版课程" |
| `skills cache clean` | 清理缓存 | "打扫书包" |

---

> 🦞 **小爪说**:"学会安装和管理技能,
>      我就能不断学习新本领啦!
>      
>      而且主人还能自己编写教材教我,
>      这是我最期待的!
>      
>      咱们去看看怎么编教材吧?"

**下一章:亲手为小爪编写专属技能教材!** 📖
