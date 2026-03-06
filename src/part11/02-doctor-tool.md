# Doctor 工具

`openclaw doctor` 是 OpenClaw 提供的自动化环境检查和故障排查工具。它可以帮助你快速发现系统配置、依赖项和网络连接中的潜在问题。

## 1. 基本用法

在终端中运行以下命令：

```bash
openclaw doctor
```

该命令会执行一系列检查，并以彩色文本输出结果。

## 2. 检查项说明

`openclaw doctor` 主要检查以下内容：

- **Environment**: 操作系统、Python 版本、环境变量。
- **Dependencies**: 核心库（如 `pydantic`, `fastapi`）的版本兼容性。
- **Configuration**: `config.yaml` 的语法和关键字段。
- **Database**: 数据库连接、表结构版本。
- **Redis**: 缓存连接、响应延迟。
- **Network**: 检查是否能访问主流 AI 平台（OpenAI, Anthropic 等）的 API 接口。

## 3. 常用参数

- `--verbose`: 输出更详细的检查过程。
- `--fix`: 尝试自动修复一些常见问题（如缺失的目录、过期的缓存）。
- `--report <file>`: 将诊断结果保存到指定文件。

## 4. 诊断结果解读

- **[PASS]**: 检查项正常。
- **[WARN]**: 存在非致命问题，建议关注（如 Python 版本略旧）。
- **[FAIL]**: 关键检查失败，必须修复后才能正常运行。

## 5. 典型场景

### 5.1 首次安装后
运行 `openclaw doctor` 确保所有依赖和环境已正确配置。

### 5.2 系统升级后
升级 OpenClaw 后，运行此工具检查数据库迁移是否成功。

### 5.3 出现未知错误时
当系统行为异常且日志中没有明确线索时，`doctor` 工具可能会发现底层的环境问题。
