# 沙箱与执行安全

OpenClaw 允许 AI 代理生成并执行代码（如 Python 脚本、Shell 命令）。为了防止恶意代码逃逸或资源滥用，系统采用了严格的沙箱隔离机制。

## 执行隔离技术

### 1. 容器化沙箱 (Docker/Podman)

每个代码执行请求都在一个全新的、轻量级的容器中运行。执行完成后，容器及其文件系统会被立即销毁。

```yaml
sandbox:
  engine: "docker"
  image: "openclaw/runtime-python:3.10-slim"
  readOnlyRootfs: true
  tmpfs: ["/tmp:rw,size=64M"]
```

### 2. WebAssembly (Wasm) 沙箱

对于高性能且需要极高隔离性的任务，OpenClaw 支持在 Wasm 运行时中执行编译后的代码。Wasm 提供了天然的内存安全和指令级隔离。

## 安全策略配置

### 1. 资源限制 (Resource Quotas)

防止死循环或恶意脚本耗尽系统资源。

```yaml
sandbox:
  limits:
    cpu: 0.5        # 限制为 0.5 核
    memory: "256Mi" # 限制为 256MB 内存
    timeout: "30s"  # 执行超时时间
```

### 2. 网络访问控制

默认情况下，沙箱环境处于断网状态。如果需要访问外部 API，必须显式配置白名单。

```yaml
sandbox:
  network:
    enabled: false
    allowDomains:
      - "api.github.com"
      - "pypi.org"
```

### 3. 系统调用过滤 (seccomp)

限制容器可以发起的系统调用，防止利用内核漏洞进行逃逸。

```yaml
sandbox:
  securityContext:
    seccompProfile:
      type: "RuntimeDefault"
    allowPrivilegeEscalation: false
    runAsNonRoot: true
```

## 代码安全扫描

在执行前，OpenClaw 会对生成的代码进行静态分析：

-   **危险函数禁用**：禁止使用 `os.system`, `subprocess.Popen` (除非经过授权)。
-   **敏感词过滤**：检查代码中是否包含尝试读取 `/etc/passwd` 或 `.env` 文件的行为。

## 最佳实践

1.  **使用最小化镜像**：减少沙箱镜像中预装的工具，降低攻击面。
2.  **启用只读文件系统**：除必要的临时目录外，禁止修改沙箱环境。
3.  **监控执行日志**：实时流式传输沙箱输出，并对异常输出进行告警。
4.  **定期更新运行时**：保持 Docker 引擎和基础镜像处于最新安全版本。
