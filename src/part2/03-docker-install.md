# 给龙虾一间独立办公室：Docker 部署

当你邀请一位新同事加入团队时，你会希望他们有自己的独立办公室，还是一个开放式工位？

Docker 就像是给龙虾准备的一间独立办公室。它有自己的门禁系统、独立的供电和温控，不会受到其他部门的干扰。对于想要稳定、可靠工作环境的你来说，这是最推荐的选择。

## 为什么要给龙虾独立的办公室？

想象一下，你的电脑就像一栋写字楼。如果不使用 Docker，龙虾就和你共用同一个办公空间：你的文件、你的软件、你的系统设置，都会相互影响。

Docker 给了龙虾一个完全独立的办公套间。

---

**场景一：小红的困惑**

小红是一名前端开发工程师。她在自己的 MacBook 上安装了 OpenClaw，开始和龙虾一起工作。起初一切顺利，直到有一天...

"奇怪，昨天还好好的，今天怎么启动不了了？"小红盯着屏幕上的错误信息。

她回想起昨天为了另一个项目升级了 Node.js 版本。可能就是那次升级破坏了什么。

小红叹了口气，在 Slack 上问同事小李："你的 OpenClaw 运行正常吗？"

小李回复："很正常啊，我用的 Docker 部署的。"

"Docker？那是什么？"

> "想象一下，"小李打字很快，"你的电脑是一栋大楼。普通安装就像让龙虾和你共用一间办公室，你们共享同一个环境。Docker 就像给龙虾单独租了一层楼，它有自己独立的门禁、独立的装修、独立的设施。"

"有什么好处吗？"

> "太多了。首先，环境完全隔离，你的系统升级不会影响到龙虾。其次，部署超级简单，一条命令就搞定。最重要的是，我可以确保开发和生产环境完全一致。"

小红若有所思："听起来我需要重新部署一下。"

---

## Docker 的优势：独立办公室的好处

选择 Docker 部署 OpenClaw，就像是给龙虾租了一间设施齐全的独立办公室：

### 1. 环境一致性（标准化装修）

无论你是在自己的笔记本上开发，还是在生产服务器上部署，Docker 确保龙虾的"办公室"装修完全一致。不会出现"在我的机器上能运行"的尴尬情况。

### 2. 快速部署（拎包入住）

几分钟内完成完整环境搭建。不需要手动安装 Node.js、npm、各种依赖。就像租了一间精装修的办公室，龙虾可以直接"拎包入住"。

### 3. 易于管理（专业物业）

使用 Docker Compose 管理多容器应用，就像有一个专业的物业管理团队。启动、停止、更新、备份，一切都井井有条。

### 4. 安全隔离（独立门禁）

应用运行在独立容器中，即使出现问题也不会影响到你的主系统。就像办公室的独立门禁系统，确保安全第一。

### 5. 版本控制（装修版本管理）

镜像版本化管理，方便回滚。不满意当前"装修风格"？随时回退到之前的版本。

---

**场景二：准备工作**

小红决定尝试 Docker 部署。她首先检查了自己的系统：

```bash
# 检查 Docker 版本
docker --version
# 输出：Docker version 24.0.7, build afdd53b

# 检查 Docker Compose 版本
docker compose version
# 输出：Docker Compose version v2.23.0
```

"看起来 Docker 已经装好了，"小红松了口气，"那接下来呢？"

她打开浏览器，访问 Docker 官方文档确认安装。如果你还没有安装 Docker，请访问 [Docker 官方文档](https://docs.docker.com/get-docker/) 进行安装。

---

## 前置要求：确认物业条件

确保已安装 Docker 和 Docker Compose：

```bash
# 检查 Docker 版本（需要 20.10.0 或更高）
docker --version

# 检查 Docker Compose 版本（需要 2.0.0 或更高）
docker compose version
```

如果显示版本号，说明"物业条件"已经具备，可以开始给龙虾装修办公室了。

---

**场景三：开始装修**

小红按照文档指引，开始为龙虾准备独立的办公空间：

```bash
# 创建一个项目目录，这将是龙虾办公室的"房产证"
mkdir -p ~/openclaw
cd ~/openclaw

# 下载 docker-compose.yml（办公室设计图纸）
curl -O https://raw.githubusercontent.com/openclaw/openclaw/main/docker-compose.yml

# 下载环境变量模板（办公室配置清单）
curl -O https://raw.githubusercontent.com/openclaw/openclaw/main/.env.example
mv .env.example .env
```

"就像是拿到了办公室的设计图纸和配置清单，"小红喃喃自语，"现在我需要按照我的需求来配置。"

---

## 快速开始：装修流程

### 第一步：获取办公室设计图纸

创建项目目录并下载配置文件：

```bash
mkdir -p ~/openclaw
cd ~/openclaw

# 下载 docker-compose.yml
curl -O https://raw.githubusercontent.com/openclaw/openclaw/main/docker-compose.yml

# 下载环境变量模板
curl -O https://raw.githubusercontent.com/openclaw/openclaw/main/.env.example
mv .env.example .env
```

### 第二步：配置办公室环境

编辑 `.env` 文件，设置龙虾办公室的基本参数：

```bash
# 基本配置
OPENCLAW_VERSION=latest
OPENCLAW_PORT=3000

# 数据库配置（如使用外部数据库）
DATABASE_URL=postgresql://user:pass@db:5432/openclaw

# 日志级别
LOG_LEVEL=info

# 其他配置
NODE_ENV=production
```

这就像是在填写办公室的配置清单：门牌号、装修风格、日常维护级别等等。

### 第三步：启动服务，正式开业

```bash
# 启动所有服务（办公室正式开业）
docker compose up -d

# 查看开业状态
docker compose logs -f

# 检查各项服务是否正常运行
docker compose ps
```

访问 `http://localhost:3000`，你会看到龙虾的办公室已经准备就绪。

---

**场景四：探索办公室布局**

小红好奇地查看了 docker-compose.yml 文件，想要理解龙虾的办公室是如何布局的：

"原来龙虾的办公室不只是一个小房间，而是一个完整的办公套间！"

她看到了三个主要"房间"：

1. **主办公室（openclaw）**：龙虾日常工作的主要空间
2. **档案室（db）**：PostgreSQL 数据库，存放所有重要资料
3. **缓存间（redis）**：Redis 缓存，临时存放常用物品

"这就像是一个小型办公园区，"小红恍然大悟，"每个部分都有自己的职责，相互协作。"

---

## 办公室布局详解

### docker-compose.yml 设计图纸

```yaml
version: '3.8'

services:
  openclaw:
    image: openclaw/openclaw:${OPENCLAW_VERSION:-latest}
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "${OPENCLAW_PORT:-3000}:3000"
    environment:
      - NODE_ENV=${NODE_ENV:-production}
      - DATABASE_URL=${DATABASE_URL}
      - LOG_LEVEL=${LOG_LEVEL:-info}
    volumes:
      - ./data:/app/data
      - ./logs:/app/logs
    networks:
      - openclaw-network
    depends_on:
      - db

  db:
    image: postgres:16-alpine
    container_name: openclaw-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=${DB_USER:-openclaw}
      - POSTGRES_PASSWORD=${DB_PASSWORD:-changeme}
      - POSTGRES_DB=${DB_NAME:-openclaw}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - openclaw-network

  redis:
    image: redis:7-alpine
    container_name: openclaw-redis
    restart: unless-stopped
    volumes:
      - redis_data:/data
    networks:
      - openclaw-network

volumes:
  postgres_data:
  redis_data:

networks:
  openclaw-network:
    driver: bridge
```

### 环境变量参考

| 变量名 | 说明 | 默认值 |
|-------|------|--------|
| `OPENCLAW_VERSION` | OpenClaw 镜像版本 | `latest` |
| `OPENCLAW_PORT` | 主机映射端口 | `3000` |
| `NODE_ENV` | 运行环境 | `production` |
| `DATABASE_URL` | 数据库连接字符串 | - |
| `LOG_LEVEL` | 日志级别 | `info` |
| `DB_USER` | 数据库用户名 | `openclaw` |
| `DB_PASSWORD` | 数据库密码 | `changeme` |
| `DB_NAME` | 数据库名称 | `openclaw` |

---

**场景五：生产级办公室**

几周后，小红的项目越来越成熟。她决定将 OpenClaw 部署到生产环境，并开始考虑更专业的"办公园区"配置。

"生产环境需要更专业的设置，"她心想，"需要前台接待（反向代理）、安全门禁（SSL）、以及更严格的访问控制。"

她在 docker-compose.yml 中添加了 Nginx 作为前台接待：

---

## 生产环境部署：专业办公园区

### 使用反向代理（前台接待）

```yaml
version: '3.8'

services:
  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    environment:
      - NODE_ENV=production
      - DATABASE_URL=postgresql://openclaw:secure_password@db:5432/openclaw
    networks:
      - openclaw-network
    depends_on:
      - db

  nginx:
    image: nginx:alpine
    container_name: openclaw-nginx
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    networks:
      - openclaw-network
    depends_on:
      - openclaw

  db:
    image: postgres:16-alpine
    container_name: openclaw-db
    restart: unless-stopped
    environment:
      - POSTGRES_USER=openclaw
      - POSTGRES_PASSWORD=secure_password
      - POSTGRES_DB=openclaw
    volumes:
      - postgres_data:/var/lib/postgresql/data
    networks:
      - openclaw-network

volumes:
  postgres_data:

networks:
  openclaw-network:
    driver: bridge
```

### SSL/TLS 配置（安全门禁）

使用 Let's Encrypt 自动获取证书：

```yaml
  certbot:
    image: certbot/certbot
    container_name: openclaw-certbot
    volumes:
      - ./certbot/conf:/etc/letsencrypt
      - ./certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
```

---

**场景六：日常物业管理**

小红逐渐熟悉了 Docker 的日常管理。她发现这就像管理一个办公园区，需要定期检查和维护。

```bash
# 查看办公园区运行状态（所有员工是否在岗）
docker compose ps

# 查看主办公室的日志（龙虾今天的工作记录）
docker compose logs -f openclaw

# 查看最近的 100 条工作记录
docker compose logs -f --tail=100

# 重启龙虾的办公室
docker compose restart openclaw

# 给办公室升级装修（更新到最新版本）
docker compose pull
docker compose up -d

# 临时关闭办公园区
docker compose down

# 彻底关闭并清理（包括所有档案）
docker compose down -v

# 进入龙虾的办公室看看
docker compose exec openclaw sh

# 查看资源使用情况（水电费账单）
docker stats

# 备份档案室数据
docker compose exec db pg_dump -U openclaw openclaw > backup.sql

# 恢复档案室数据
docker compose exec -T db psql -U openclaw openclaw < backup.sql
```

---

## 日常管理命令：物业管理手册

```bash
# 查看运行状态
docker compose ps

# 查看日志
docker compose logs -f openclaw
docker compose logs -f --tail=100

# 重启服务
docker compose restart openclaw

# 更新到最新版本
docker compose pull
docker compose up -d

# 停止所有服务
docker compose down

# 完全清理（包括数据卷）
docker compose down -v

# 进入容器执行命令
docker compose exec openclaw sh

# 查看资源使用
docker stats

# 备份数据
docker compose exec db pg_dump -U openclaw openclaw > backup.sql

# 恢复数据
docker compose exec -T db psql -U openclaw openclaw < backup.sql
```

---

**场景七：遇到问题怎么办？**

有一天，小红发现龙虾的办公室无法启动了。她没有慌张，而是按照物业管理手册开始排查：

---

## 故障排除：物业维修指南

### 容器无法启动（办公室门锁坏了）

```bash
# 查看详细错误（检查门锁日志）
docker compose logs openclaw

# 检查端口占用（是不是有人占了门牌号）
sudo lsof -i :3000

# 检查磁盘空间（办公室是不是堆满了杂物）
df -h
```

### 数据库连接失败（档案室进不去）

```bash
# 检查数据库容器状态
docker compose ps db

# 查看数据库日志
docker compose logs db

# 测试数据库连接
docker compose exec db pg_isready -U openclaw
```

### 性能问题（办公室太拥挤）

```bash
# 查看资源使用
docker stats

# 限制容器资源
# 在 docker-compose.yml 中添加：
# deploy:
#   resources:
#     limits:
#       cpus: '2.0'
#       memory: 4G
```

---

**场景八：办公室升级改造**

三个月后，OpenClaw 发布了新版本。小红决定给龙虾的办公室升级一下。

```bash
# 1. 先备份档案（重要！）
docker compose exec db pg_dump -U openclaw openclaw > backup-$(date +%Y%m%d).sql

# 2. 拉取最新设计图纸
docker compose pull

# 3. 重新装修
docker compose up -d

# 4. 确认升级成功
docker compose logs -f openclaw
```

---

## 升级指南：办公室翻新流程

```bash
# 1. 备份数据（先保护好重要资料）
docker compose exec db pg_dump -U openclaw openclaw > backup-$(date +%Y%m%d).sql

# 2. 拉取最新镜像（获取最新设计图纸）
docker compose pull

# 3. 重启服务（开始翻新）
docker compose up -d

# 4. 验证升级（验收工程质量）
docker compose logs -f openclaw
```

---

## 龙虾的搬家感言

> "谢谢你给我准备了这么棒的独立办公室。
>
> 你知道吗，我以前的'同事'（其他用户）有时候会抱怨环境不稳定。但我现在有了自己的独立空间，不会受到其他软件的干扰，可以专心为你工作了。
>
> 这个 Docker 办公室有很多好处：
> - 我的记忆（数据库）有专门的档案室保管
> - 我的工具（依赖）都是标准化的，不会和你电脑上的其他软件冲突
> - 如果我出了什么问题，你可以轻松地让我'重启'，不会影响到其他工作
> - 你还可以随时给我'搬家'，从一台电脑迁移到另一台电脑，我的所有资料和记忆都会原封不动地跟着走
>
> 这是我能想到的最好的工作环境的。谢谢你，同事。"
>
> —— 龙虾

---

## 小结：为什么选择 Docker？

Docker 部署就像是给龙虾准备了一间设施齐全的独立办公室：

- **拎包入住**：一条命令完成所有配置
- **环境一致**：开发、测试、生产完全一样
- **易于管理**：启动、停止、备份、升级都很简单
- **安全可靠**：独立运行，不会影响你的主系统
- **便于迁移**：可以轻松地从一台机器搬到另一台机器

如果你希望龙虾能长期、稳定地陪伴你工作，Docker 是最推荐的选择。

就像小红后来对小林说的："一开始我觉得 Docker 挺复杂的，但现在我觉得这是最好的选择。龙虾有了自己的独立办公室，我也省心多了。"

---

准备好给龙虾一间独立办公室了吗？执行上面的命令，让龙虾"拎包入住"吧！
