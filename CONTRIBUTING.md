# OpenClaw 完全指南贡献指南

感谢你对本项目的兴趣！本指南欢迎各种形式的贡献。

## 如何贡献

### 1. 报告问题

如果你发现：
- 内容错误或过时的信息
- 链接失效
- 排版或显示问题

请提交 [Issue](https://github.com/yourname/openclaw-cookbook/issues)，包含：
- 问题描述
- 所在章节和页面
- 建议的修正（如有）

### 2. 提交内容

想要添加新内容或改进现有内容？

1. Fork 本仓库
2. 创建你的分支 (`git checkout -b feature/amazing-content`)
3. 提交更改 (`git commit -m 'Add some amazing content'`)
4. 推送到分支 (`git push origin feature/amazing-content`)
5. 创建 Pull Request

### 3. 写作规范

#### 语言风格
- **通俗易懂**：使用生活化比喻，避免过度学术化
- **循序渐进**：从基础到进阶，层次分明
- **实例丰富**：提供具体的命令和配置示例

#### 格式要求
- 使用 Markdown 语法
- 标题使用 `#` 层级清晰
- 代码块标注语言类型
- 适当使用表格和列表

#### 专业术语
- 首次出现专业术语时给出解释
- 保留英文原名（如 OpenClaw, Skill, Gateway）
- 使用约定俗成的中文翻译

### 4. 内容建议

我们特别欢迎以下内容：

- **实战案例**：真实工作场景的应用
- **故障排查**：常见问题及解决方案
- **性能优化**：提升效率的技巧
- **新功能介绍**：OpenClaw 新特性的使用指南
- **国产适配**：国内用户的使用经验

## 开发流程

### 本地预览

```bash
# 安装 mdBook
cargo install mdbook

# 克隆仓库
git clone https://github.com/yourname/openclaw-cookbook.git
cd openclaw-cookbook

# 启动预览服务器
mdbook serve --open
```

### 构建测试

```bash
# 构建书籍
mdbook build

# 检查输出
ls book/
```

## 内容结构

```
src/
├── part1/    # 快速开始
├── part2/    # 环境配置
├── part3/    # Gateway 配置
├── part4/    # 聊天通道
├── part5/    # AI 模型
├── part6/    # 技能系统
├── part7/    # 打工人实战
├── part8/    # 自动化
├── part9/    # 安全
├── part10/   # 高级功能
├── part11/   # 故障排查
└── part12/   # 附录
```

## 审核流程

1. 提交 PR 后，维护者会在 3 个工作日内审核
2. 可能需要根据反馈进行修改
3. 通过后合并到主分支
4. 自动部署到 GitHub Pages

## 行为准则

- 保持友善和尊重
- 接受建设性批评
- 关注内容质量
- 尊重他人的时间和努力

## 许可证

通过贡献内容，你同意将其授权给本项目使用 MIT 许可证。

## 联系方式

如有疑问，可以通过以下方式联系：

- 提交 Issue
- 发送邮件到：your-email@example.com
- 加入社区讨论

---

感谢你的贡献！🦞
