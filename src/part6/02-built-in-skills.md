# 内置技能详解——小爪的天赋本能

就像每只龙虾天生就有独特的本能,OpenClaw 也自带了一些与生俱来的"天赋技能"。这些技能随小爪一起"出生",无需额外学习,开箱即用。

---

## 小爪的天赋展示

想象一下小爪向你骄傲地展示它的本领:

> 🦞 **小爪**:"主人!虽然我刚来到你家,但我可不是什么都不会哦!
>      让我给你露几手我的天赋本能!"

---

## git-master:版本控制大师

### 天赋介绍

小爪对 Git 有着天生的敏感度。它能:
- 闻出代码提交的味道(识别好的/坏的 commit message)
- 在代码历史中穿梭自如(bisect 找 bug)
- 像整理房间一样整理分支(rebase、squash)

### 对话示例

```
你:"小爪,我刚写了些代码,帮我提交一下。"

小爪:"好嘞!让我看看你的改动...
     
     嗯...你修改了 3 个文件:
     - auth.js:添加了登录验证
     - user.js:更新了用户模型
     - utils.js:修复了一个工具函数
     
     等等,你的 commit message 只有'update'两个字?
     这可不行!让我教你写规范的提交信息:
     
     好的提交应该是这样:
     ```
     feat(auth): add OAuth2 login support
     
     - Implement Google OAuth2 flow
     - Add token refresh mechanism  
     - Update user model with provider field
     
     Refs: #123
     ```
     
     我来帮你重写吧!"
```

### 核心本领展示

**场景 1:整理杂乱的提交**

```
你:"小爪,我最近提交了 8 次,太乱了,能整理一下吗?"

小爪:"让我看看你的提交历史...

     1. WIP: temp changes
     2. fix typo
     3. add feature X part 1
     4. add feature X part 2
     5. fix bug in feature X
     6. refactor utils
     7. update tests
     8. oops, fix test
     
     哎呀,这可真乱!我建议把这 8 个提交合并成 3 个:
     
     - feat: implement feature X with OAuth
     - refactor: extract utility functions
     - test: add comprehensive test coverage
     
     用 interactive rebase 来操作,我来帮你?"

你:"好!"

小爪:"[挥舞小钳子]搞定!现在提交历史干干净净,
     以后回头看也不会头疼啦!"
```

**场景 2:追查代码"凶手"**

```
你:"小爪,这段代码是谁删掉的?为什么删?"

小爪:"让我用 git-blame 追踪一下...
     
     找到了!是张三在 3 个月前删的。
     让我看看当时的提交信息...
     
     commit abc1234
     Author: 张三 <zhangsan@company.com>
     Date:   2024-01-15
     
     refactor: remove deprecated API endpoint
     
     - The /api/v1/users endpoint was deprecated in v2.0
     - All clients have migrated to /api/v2/users
     - This reduces maintenance burden
     
     原来是这样!这个 API 在 v2.0 就废弃了,
     因为所有客户端都迁移到新版本了。
     
     需要我帮你确认一下当前代码是否还在用旧 API 吗?"
```

**场景 3:用 bisect 捉 bug**

```
你:"小爪,我怀疑上周某个提交引入了 bug,能找出来吗?"

小爪:"没问题!用 git bisect 来'二分查找' culprit。

     首先,告诉我:
     - 哪个版本是好的?
     - 哪个版本有 bug?
     
     [你告诉它]
     
     好的,在 50 个提交中查找...开始 bisect...
     
     第 1 轮:测试中间版本...好的
     第 2 轮:测试后半部分...有 bug
     第 3 轮:缩小范围...有 bug
     第 4 轮:找到啦!
     
     凶手是 commit def5678!
     
     标题: 'feat: optimize database query'
     
     让我看看具体改了什么...
     哦!优化查询时漏掉了一个边界条件,
     导致空数据时报错。
     
     需要我帮你生成修复补丁吗?"
```

### 触发词(小爪的敏感词)

只要你说这些词,小爪就会激活 Git 本能:

- `commit`, `提交`, `git`
- `rebase`, `squash`, `整理提交`
- `blame`, `谁改的`, `谁删的`
- `bisect`, `找 bug`, `哪个提交`
- `branch`, `分支`, `合并`

### 实战指令模板

```
"小爪,我要 rebase feature/login 到 main,解决冲突"
"小爪,帮我写个符合规范的 commit message"  
"小爪,找出谁删掉了这段代码"
"小爪,检查当前分支是否需要 squash"
"小爪,看看最近的提交历史,有什么问题吗?"
```

---

## dev-browser:网页冲浪高手

### 天赋介绍

小爪天生就会"网上冲浪"。它能:
- 在网页间自由穿梭(导航)
- 像侦探一样提取信息(数据抓取)
- 帮你填表、截图、自动化操作

### 对话示例

**场景 1:访问网页提取信息**

```
你:"小爪,帮我看看这个 API 文档,提取所有 endpoint。"

小爪:"好的,我去瞅瞅...

     [打开浏览器]
     [访问 https://api.example.com/docs]
     
     找到了!这个 API 有 12 个 endpoint:
     
     GET    /api/v1/users          - 获取用户列表
     POST   /api/v1/users          - 创建用户
     GET    /api/v1/users/{id}     - 获取单个用户
     PUT    /api/v1/users/{id}     - 更新用户
     DELETE /api/v1/users/{id}     - 删除用户
     GET    /api/v1/orders         - 获取订单列表
     POST   /api/v1/orders         - 创建订单
     ...
     
     需要我把这些整理成表格吗?
     或者生成一个 Postman collection?"
```

**场景 2:自动化填表**

```
你:"小爪,帮我登录这个网站,然后下载报表。"

小爪:"没问题!给我账号密码...
     
     [访问登录页面]
     [在 username 框输入...]
     [在 password 框输入...]
     [点击登录按钮]
     
     登录成功!
     
     [导航到报表页面]
     [选择日期范围:上个月]
     [点击下载]
     
     搞定!报表已保存到 downloads/report_2024_03.csv
     
     要我打开看看内容对不对吗?"
```

**场景 3:网页截图**

```
你:"小爪,截图这个网页的首屏,我要给设计师看。"

小爪:"好嘞!有几种截图方式:
     
     1. 只截首屏(可见区域)
     2. 截全页(从头滚到尾)
     3. 只截某个元素(比如 hero 区域)
     
     你想要哪种?"

你:"全页吧。"

小爪:"[截图中...]
     
     搞定!全页截图已保存。
     分辨率 1920x4850,文件大小 1.2MB。
     
     顺便说一句,这个页面加载有点慢,
     首屏加载用了 2.3 秒,建议优化一下图片。"
```

### 触发词

- `browse`, `visit`, `打开网页`, `访问`
- `scrape`, `extract`, `抓取`, `提取`
- `login`, `fill form`, `登录`, `填表`
- `screenshot`, `截图`, `拍照`
- `automate`, `自动化`, `测试网站`

### 实战指令模板

```
"小爪,访问这个 API 文档,提取所有 endpoint"
"小爪,截图这个网页的 hero 区域"
"小爪,帮我登录这个网站,然后获取 dashboard 数据"
"小爪,抓取这个页面的所有链接,保存到文件"
"小爪,测试这个表单,看看提交是否正常"
```

---

## frontend-ui-ux:界面设计天才

### 天赋介绍

小爪有着与生俱来的审美眼光。即使没有设计稿,它也能:
- 创建美观实用的界面
- 推荐合适的布局和配色
- 生成响应式设计

### 对话示例

**场景 1:设计登录表单**

```
你:"小爪,帮我设计一个登录表单。"

小爪:"好呀!让我先问问需求:
     
     1. 只需要登录,还是也要注册/找回密码?
     2. 目标用户是谁?(B2B 还是 C 端)
     3. 有品牌色要求吗?
     4. 需要社交登录吗(Google/GitHub)?
     
     [你回答了]
     
     好的!我建议这样设计:
     
     **布局**:居中卡片式,简洁大方
     **配色**:主色用你们的品牌蓝 #0066FF,
            背景用浅灰 #F5F5F5
     **交互**:
        - 实时验证邮箱格式
        - 密码强度指示器
        - 加载状态动画
        - 错误提示用红色边框+文字
     
     我给你画个线框图...
     
     [生成 ASCII 线框图]
     
     然后这是 React + Tailwind 的实现代码:
     
     ```jsx
     <LoginCard>
       <Logo />
       <EmailInput 
         validation={realtime} 
       />
       <PasswordInput
         strengthMeter={true}
       />
       <LoginButton />
       <SocialLogin />
     </LoginCard>
     ```
     
     要完整代码吗?"
```

**场景 2:优化 Dashboard 布局**

```
你:"小爪,看看我的 Dashboard,怎么布局更好?"

小爪:"让我看看现在的设计...
     
     嗯,数据很多但有点乱。我建议重新组织:
     
     **新布局方案**:
     
     ┌─────────────────────────────────────┐
     │  顶部:搜索栏 + 用户菜单              │
     ├──────────┬──────────────────────────┤
     │          │                          │
     │  左侧    │    主内容区               │
     │  导航栏  │                          │
     │  (固定)  │  ┌────────────────────┐  │
     │  240px   │  │  KPI 卡片区(4列)   │  │
     │          │  ├────────────────────┤  │
     │          │  │  数据表格          │  │
     │          │  ├────────────────────┤  │
     │          │  │  趋势图表          │  │
     │          │  └────────────────────┘  │
     │          │                          │
     └──────────┴──────────────────────────┘
     
     **改进点**:
     1. 固定导航栏,方便快速跳转
     2. KPI 卡片用 4 列网格,一目了然
     3. 表格加筛选和排序功能
     4. 图表用卡片包裹,增加层次感
     
     要我生成详细的 CSS 代码吗?"
```

**场景 3:推荐配色方案**

```
你:"小爪,给我推荐一个适合金融产品的配色。"

小爪:"金融产品要传递专业、可信、稳重的感觉。
     
     **推荐配色方案**:
     
     主色:深蓝 #003366 (信任、专业)
     辅色:金色 #C9A961 (财富、品质)
     背景:米白 #FAFAF8 (柔和、舒适)
     文字:深灰 #333333 (易读)
     强调:翠绿 #00A86B (增长、积极)
     警告:橙红 #E85D04 (风险、注意)
     
     **使用比例**:
     - 70% 背景色
     - 20% 主色
     - 5% 辅色
     - 3% 强调色
     - 2% 警告色
     
     这是预览:
     
     [生成色板预览图]
     
     符合金融行业的调性,也满足无障碍标准(WCAG AA)。
     喜欢吗?"
```

### 触发词

- `design`, `layout`, `ui`, `设计`
- `component`, `style`, `theme`, `组件`, `样式`
- `responsive`, `mobile-first`, `响应式`
- `color`, `配色`, `颜色`
- `typography`, `字体`, `排版`

### 实战指令模板

```
"小爪,帮我设计一个设置页面的布局"
"小爪,这个按钮样式怎么改进?"
"小爪,创建一个响应式的卡片组件"
"小爪,推荐一个适合医疗产品的配色方案"
"小爪,优化这个 mobile 端的导航"
```

---

## playwright:自动化测试专家

### 天赋介绍

小爪天生就是测试高手。它能:
- 编写端到端(E2E)测试
- 自动运行并分析失败原因
- 截图对比发现视觉回归

### 对话示例

**场景 1:生成测试脚本**

```
你:"小爪,帮我为登录流程写个 e2e 测试。"

小爪:"好的!登录流程的关键路径是:
     
     1. 访问 /login 页面
     2. 输入正确的用户名密码
     3. 点击登录按钮
     4. 验证跳转到 /dashboard
     5. 验证显示了用户信息
     
     还有异常场景:
     - 错误的密码应该显示错误提示
     - 空表单提交应该验证必填
     
     我来生成 Playwright 测试代码:
     
     ```typescript
     import { test, expect } from '@playwright/test';
     
     test.describe('Login Flow', () => {
       test('successful login', async ({ page }) => {
         await page.goto('/login');
         await page.fill('[name="email"]', 'user@example.com');
         await page.fill('[name="password"]', 'correct-password');
         await page.click('button[type="submit"]');
         
         // 验证跳转
         await expect(page).toHaveURL('/dashboard');
         
         // 验证显示用户信息
         await expect(page.locator('.user-name'))
           .toContainText('John Doe');
       });
       
       test('failed login shows error', async ({ page }) => {
         await page.goto('/login');
         await page.fill('[name="email"]', 'user@example.com');
         await page.fill('[name="password"]', 'wrong-password');
         await page.click('button[type="submit"]');
         
         // 验证错误提示
         await expect(page.locator('.error-message'))
           .toBeVisible();
       });
     });
     ```
     
     要运行测试看看吗?"
```

**场景 2:调试失败的测试**

```
你:"小爪,这个测试失败了,帮我看看怎么回事。"

小爪:"让我分析失败日志...
     
     错误信息:
     'Timeout 5000ms exceeded waiting for locator(.user-name)'
     
     嗯,定位器找不到 .user-name 元素。
     
     可能的原因:
     1. 选择器写错了
     2. 页面还没加载完就去找了
     3. 登录后没显示用户信息
     
     让我打开 trace 看看实际页面...
     
     找到问题了!页面确实跳转到了 /dashboard,
     但用户信息在 .user-profile 里,不是 .user-name。
     
     把选择器改成 `.user-profile .name` 就好了。
     
     要我帮你修复吗?"
```

### 触发词

- `test`, `e2e test`, `automation`, `测试`
- `playwright`, `puppeteer`, `selenium`
- `screenshot`, `visual test`, `截图测试`
- `trace`, `debug`, `调试`

### 实战指令模板

```
"小爪,为这个用户注册流程写个 e2e 测试"
"小爪,帮我调试这个失败的测试"
"小爪,给关键页面截图做视觉回归"
"小爪,生成测试覆盖率报告"
"小爪,把这个手动测试步骤转成自动化脚本"
```

---

## skill-creator:技能创造导师

### 天赋介绍

最神奇的是,小爪天生就会教别的龙虾!它能:
- 帮你设计新技能的课程大纲
- 生成标准的 SKILL.md 模板
- 验证技能格式是否正确

### 对话示例

**场景 1:创建新技能**

```
你:"小爪,我想创建一个 Docker 技能,教我其他龙虾用 Docker。"

小爪:"好主意!让我帮你设计这门课程。
     
     首先,确定课程目标:
     - 学会 Docker 基础命令?
     - 能写 Dockerfile?
     - 会编排 docker-compose?
     - 还是精通 K8s 部署?
     
     [你回答了]
     
     好的!我建议课程大纲:
     
     **Docker 高手课程**
     
     第 1 章:Docker 基础
     - 镜像 vs 容器
     - 常用命令(run, ps, exec, stop)
     
     第 2 章:Dockerfile 编写
     - 基础指令(FROM, COPY, RUN)
     - 多阶段构建
     - 最佳实践
     
     第 3 章:Docker Compose
     - 服务编排
     - 网络和存储
     
     触发词建议:
     - docker, 容器, 镜像
     - dockerfile, 构建
     - compose, 编排
     
     我现在生成课程模板吗?"

你:"生成吧!"

小爪:"[生成 SKILL.md]搞定!
     
     模板包含:
     ✓ 标准元数据格式
     ✓ 课程大纲结构
     ✓ 示例对话
     ✓ 工具配置模板
     
     你可以根据实际需求填充内容。
     需要我解释哪个部分吗?"
```

**场景 2:验证技能格式**

```
你:"小爪,帮我检查这个技能配置对不对。"

小爪:"让我用 skill-creator 的验证功能检查...
     
     扫描文件:./my-skill/SKILL.md
     
     ✓ 元数据完整(name, version, description)
     ✓ 触发词至少 3 个
     ✓ 工具引用有效
     ⚠️ 知识库文件不存在:advanced-topics.md
     ✗ 缺少示例对话
     
     **建议修复**:
     1. 创建 knowledge/advanced-topics.md 或从列表移除
     2. 在 SKILL.md 中添加 Examples 章节,展示典型对话
     
     要我帮你生成示例对话吗?"
```

### 触发词

- `create skill`, `new skill`, `创建技能`
- `SKILL.md`, `技能开发`
- `validate`, `验证`
- `publish`, `发布`

### 实战指令模板

```
"小爪,帮我创建一个 Kubernetes 技能"
"小爪,检查这个技能配置是否正确"
"小爪,给这个技能写个好用的 SKILL.md"
"小爪,准备发布到 ClawHub"
```

---

## 天赋组合技

最厉害的是,小爪可以同时运用多项天赋!

### 组合示例 1:网页设计工作流

```
你:"小爪,访问这个设计网站,提取配色方案,然后应用到我的组件。"

小爪:"收到!启动多技能协作模式:

     1. [dev-browser] 访问网站,提取颜色值
     2. [frontend-ui-ux] 生成设计 token
     3. 应用到你的组件
     
     搞定!这是更新后的组件代码,
     颜色已经替换为网站上的配色方案。
     要看看效果吗?"
```

### 组合示例 2:测试+截图+设计审查

```
你:"小爪,测试这个登录页面,截图对比设计稿。"

小爪:"没问题!多技能联动:

     1. [playwright] 编写并运行测试
     2. [dev-browser] 截图保存
     3. [frontend-ui-ux] 对比设计稿
     
     结果:
     ✓ 所有测试通过
     ✓ 截图已保存
     ⚠️ 与设计稿有 2 处差异:
        - 按钮圆角设计稿是 8px,实际是 4px
        - 标题字体大小不一致
     
     要我生成修复 CSS 吗?"
```

---

## 查看技能详情

你可以随时询问小爪的能力详情:

```bash
# 查看特定技能的详细信息
openclaw skills info git-master

小爪:"git-master 技能详情:
     版本: 2.1.0
     作者: OpenClaw Team
     触发词: commit, rebase, blame, bisect...
     依赖工具: git-cli, file-manager
     使用次数: 1,234 次
     评分: ⭐4.9/5.0
     
     最近更新:新增了对 git-worktree 的支持"

# 查看技能触发词列表
openclaw skills triggers

# 查看技能使用统计
openclaw skills stats
```

---

## 临时禁用技能

有时候你想让小爪"忘记"某项本领(比如避免误触发):

```bash
# 在会话中临时禁用
openclaw skills disable playwright --session

小爪:"好的,我会暂时不用 playwright 技能。
     (但下次重启后就会恢复哦)"

# 永久禁用
openclaw skills disable frontend-ui-ux

小爪:"frontend-ui-ux 技能已禁用。
     以后你说'设计'时,我不会自动激活设计模式了。
     需要时再叫我打开~"
```

---

## 与小爪的日常对话

### 早晨检查代码

```
你:"小爪,看看我昨天提交的代码有没有问题。"

小爪:"好的,让我检查一下...
     
     [git-master 启动]
     
     检查了 5 个提交:
     ✓ 提交信息规范
     ✓ 代码风格统一
     ✓ 没有大文件提交
     ⚠️ 第 3 个提交里有个 console.log 忘记删了
     
     建议:用 amend 修复一下?"
```

### 设计新功能

```
你:"小爪,我要做个新功能,帮我设计一下界面。"

小爪:"[frontend-ui-ux 启动]
     
     什么功能?给我讲讲需求...
     
     [你描述了]
     
     好的,我建议这样设计...
     [详细设计方案]
     
     要我顺便生成测试用例吗?"
```

### 自动化测试

```
你:"小爪,给这个新功能写测试。"

小爪:"[playwright 启动]
     
     好嘞!基于你的功能描述,
     我写了 6 个测试用例:
     
     1. 正常流程测试
     2. 边界条件测试
     3. 错误处理测试
     ...
     
     运行一下看看?
     
     [运行测试]
     
     全部通过!代码质量不错嘛~"
```

---

## 最佳实践

### 1. 明确触发词

```
❌ 模糊:"小爪,帮我弄一下 Git"
✅ 明确:"小爪,帮我 rebase 分支"
```

### 2. 技能组合

```
复杂任务 = 多个简单技能组合

比如:网站重构 = dev-browser(抓取) + 
                frontend-ui-ux(设计) + 
                playwright(测试)
```

### 3. 定期更新

```
小爪:"主人,有几个技能有新版本了!
     更新后可以支持更多功能哦~
     
     要更新吗?(y/n)"
```

### 4. 反馈改进

```
你:"小爪,刚才 git rebase 的建议不太对..."

小爪:"啊!谢谢反馈!
     我会记住这个问题,
     下次遇到类似情况会改进的。
     
     (已记录到反馈日志)"
```

---

## 小爪的天赋总结

| 天赋技能 | 核心能力 | 典型场景 |
|---------|---------|---------|
| git-master | Git 操作专家 | 代码审查、历史追溯、分支整理 |
| dev-browser | 网页自动化 | 数据抓取、表单填写、截图验证 |
| frontend-ui-ux | 界面设计 | 布局设计、配色方案、组件开发 |
| playwright | 测试专家 | E2E 测试、视觉回归、调试分析 |
| skill-creator | 技能创造 | 开发新技能、验证格式、发布准备 |

内置技能是 OpenClaw 的核心竞争力。熟练掌握它们,你的小爪就能成为全能开发助手!

---

> 🦞 **小爪说**:"这些天赋让我能帮主人做很多事!
>      但我的能力不止于此...
>      技能学校(ClawHub)里还有更多本领等着我学呢!
>      咱们去看看?"

**准备好送小爪去技能学校进修了吗?下一章带你去 ClawHub!** 🎓
