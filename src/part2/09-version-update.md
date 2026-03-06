# 版本管理与更新

OpenClaw 是一个快速迭代的项目。为了获得最新的功能和安全修复，定期更新您的 OpenClaw 实例非常重要。本章将介绍如何管理版本并安全地进行更新。

## 1. 检查当前版本

在 OpenClaw 目录中运行：
```bash
npm run version
```
或者查看 `package.json` 中的 `version` 字段。

## 2. 更新原生安装 (Git)

如果您是通过克隆 Git 仓库安装的，请按照以下步骤更新：

### 备份配置
在更新之前，建议备份您的 `.env` 文件和任何自定义数据。
```bash
cp .env .env.bak
```

### 拉取最新代码
```bash
git pull origin main
```

### 更新依赖并重新构建
```bash
npm install
npm run build
```

### 重启服务
如果您使用 PM2：
```bash
pm2 restart openclaw
```
如果您使用 Systemd：
```bash
sudo systemctl restart openclaw
```

## 3. 更新 Docker 部署

Docker 更新非常简单：

### 拉取最新镜像
```bash
docker compose pull
```

### 重启容器
```bash
docker compose up -d
```

### 清理旧镜像 (可选)
```bash
docker image prune -f
```

## 4. 处理破坏性变更 (Breaking Changes)

在更新之前，请务必查看 [GitHub Releases](https://github.com/openclaw/openclaw/releases) 页面。如果版本号有重大跳跃（如从 v1.x 升级到 v2.x），可能会有破坏性变更。

### 检查环境变量
新版本可能会引入新的环境变量。请对比 `.env.example` 并更新您的 `.env` 文件。

### 数据库迁移
如果 OpenClaw 引入了数据库架构更改，通常在启动时会自动运行迁移。如果需要手动运行：
```bash
npm run migrate
```

## 5. 回滚到旧版本

如果更新后出现问题，您可以轻松回滚。

### Git 回滚
```bash
git checkout <commit-hash-or-tag>
npm install
npm run build
pm2 restart openclaw
```

### Docker 回滚
修改 `docker-compose.yml` 中的镜像标签：
```yaml
image: openclaw/openclaw:1.2.3
```
然后运行 `docker compose up -d`。

## 6. 自动化更新 (不推荐用于生产)

虽然可以使用脚本自动化更新，但我们建议在生产环境中手动执行更新，以便在出现问题时及时处理。

如果您确实需要自动化，可以考虑使用 **Watchtower** 来自动更新 Docker 容器。

## 7. 常见问题与排障

### 更新后无法启动
检查日志以获取详细错误信息：
```bash
pm2 logs openclaw
# 或
docker compose logs openclaw
```

### 依赖冲突
如果 `npm install` 失败，请尝试删除 `node_modules` 并重新安装：
```bash
rm -rf node_modules package-lock.json
npm install
```

恭喜！您已经完成了 OpenClaw 指南的第二部分：安装与部署。在下一部分中，我们将深入探讨如何配置和使用 OpenClaw。
