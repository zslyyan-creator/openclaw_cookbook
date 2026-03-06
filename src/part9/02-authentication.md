# 身份验证配置

OpenClaw 提供了灵活的身份验证机制，确保只有经过授权的用户和系统能够访问其 API 和管理界面。

## 身份验证方式

### 1. API Token 验证

这是最简单且最常用的验证方式，适用于自动化脚本和内部服务调用。

**配置示例 (`config.yaml`)**:

```yaml
auth:
  tokens:
    - name: "CI/CD Pipeline"
      token: "oc_live_51P..." # 建议使用环境变量注入
      roles: ["admin"]
    - name: "Monitoring Service"
      token: "oc_live_92X..."
      roles: ["viewer"]
```

**使用方式**:
在 HTTP 请求头中包含 `Authorization` 字段：
```bash
curl -H "Authorization: Bearer oc_live_51P..." https://api.openclaw.io/v1/agents
```

### 2. OAuth2 / OIDC 验证

对于管理界面和用户访问，推荐集成企业级身份提供商（如 GitHub, Google, Okta）。

**配置示例**:

```yaml
auth:
  oauth2:
    provider: "github"
    clientId: "${GITHUB_CLIENT_ID}"
    clientSecret: "${GITHUB_CLIENT_SECRET}"
    redirectUri: "https://openclaw.example.com/auth/callback"
    allowedDomains: ["example.com"] # 限制特定域名的用户访问
```

### 3. JWT (JSON Web Token)

OpenClaw 支持验证由外部授权服务器签名的 JWT。

```yaml
auth:
  jwt:
    issuer: "https://auth.example.com"
    audience: "openclaw-api"
    jwksUri: "https://auth.example.com/.well-known/jwks.json"
```

## 角色与权限 (RBAC)

身份验证后，OpenClaw 会根据分配的角色授予权限：

-   **admin**: 拥有所有权限，包括修改全局配置和管理密钥。
-   **developer**: 可以创建和修改代理、工作流，但不能管理系统级设置。
-   **viewer**: 仅拥有只读权限，可以查看日志和状态。

## 安全建议

1.  **环境变量注入**：切勿在配置文件中明文写入 Token 或 ClientSecret。使用 `${ENV_VAR}` 语法。
2.  **Token 轮换**：定期更换长期使用的 API Token。
3.  **最小化角色分配**：为服务账号分配 `viewer` 或 `developer` 角色，而非 `admin`。
4.  **启用 HTTPS**：身份验证信息在传输过程中必须加密。
