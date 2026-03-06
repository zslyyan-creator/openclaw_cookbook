# 远程办公设置：云服务器部署

想象一下，你的新同事不住在公司附近，而是在另一个城市办公。你需要为他们准备一个远程办公环境：稳定的网络、安全的连接、以及能够24小时运转的基础设施。

在云服务器（VPS）上部署 OpenClaw，就是给龙虾设置一个远程办公室。这样，无论你身在何处，只要连接网络，就能随时与这位远程同事协作。

## 为什么选择远程办公？

---

**场景一：小张的需求**

小张是一名自由职业者，经常需要在不同的城市间奔波。他有一个困扰：

"我在家的时候，OpenClaw 运行得很好。但当我出门旅行，用笔记本电脑连接时，总是感觉不太方便。"

小张的朋友小陈听了他的困扰，提议道："你有没有考虑过把 OpenClaw 部署到云服务器上？"

"云服务器？"

> "对，就像是给龙虾租了一个固定的远程办公室。无论你是在家里、咖啡厅，还是在酒店，只要连接网络，就能和龙虾保持联系。"

小张眼睛一亮："这样我就不用总是带着电脑了？"

> "没错！而且云服务器可以24小时运行。你可以让龙虾在你睡觉的时候帮你处理邮件、监控服务器、执行定时任务。"

"听起来很棒！但设置起来复杂吗？"

> "其实并不难。我来教你。"

---

## 选择办公地点：VPS 提供商

就像为远程员工选择办公地点一样，你需要选择一个可靠的 VPS 提供商。以下是几个推荐的选择：

| 提供商 | 特点 | 适合场景 |
|--------|------|----------|
| **DigitalOcean** | 简单易用，文档丰富 | 新手入门，快速部署 |
| **Linode (Akamai)** | 优秀的网络性能 | 对网络质量要求高的场景 |
| **Vultr** | 全球节点多，价格实惠 | 需要特定地区服务器 |
| **AWS Lightsail** | 与 AWS 生态集成 | 已有 AWS 用户 |
| **阿里云/腾讯云** | 国内访问速度快 | 主要用户在国内 |

**最低配置要求**：至少 1GB 内存，推荐 2GB 或更多。

---

**场景二：选择办公地点**

小张对比了几家 VPS 提供商后，选择了 DigitalOcean。

"为什么选择 DigitalOcean？"小陈问道。

"主要是看中了它的简单性，"小张解释道，"界面很直观，文档也很详细。而且 1GB 内存的 Droplet 一个月只要 6 美元，性价比不错。"

小陈点头："明智的选择。DigitalOcean 确实很适合入门。等以后需求增长了，你可以随时升级配置。"

小张创建了账户，选择了一个 Ubuntu 22.04 的服务器，位于新加坡数据中心。

---

## 初始服务器设置：入职第一天

在正式"雇佣"龙虾之前，你需要先确保办公环境安全且规范。这就像新员工入职时的各种手续。

### 更新系统（检查办公设施）

```bash
sudo apt update && sudo apt upgrade -y
```

就像检查办公室的空调、照明是否正常，你需要确保系统是最新的。

### 创建非 root 用户（给龙虾工牌）

出于安全考虑，我们不应该用 root 用户运行 OpenClaw。就像员工不应该拿着万能钥匙到处走。

```bash
# 创建新用户
adduser lobster
# 按照提示设置密码

# 添加到 sudo 组
usermod -aG sudo lobster

# 切换到新用户
su - lobster
```

### 配置防火墙（安装门禁系统）

```bash
# 允许 SSH 连接（门禁系统的管理员通道）
sudo ufw allow ssh

# 允许 OpenClaw 服务端口
sudo ufw allow 3000

# 启用防火墙
sudo ufw enable

# 检查状态
sudo ufw status
```

---

**场景三：安全设置对话**

小张按照指南设置服务器，但在防火墙配置这一步停了下来。

"小陈，我需要开放哪些端口？"

> "最基本的需要开放 22 端口（SSH）和 3000 端口（OpenClaw 默认端口）。"

"那 80 和 443 呢？"

> "如果你打算用 Nginx 做反向代理，并且想通过域名访问，就需要开放。不过初期可以先用 3000 端口测试。"

小张继续操作，很快完成了基础安全设置。

---

## 安装依赖环境：配备办公用品

现在我们需要为龙虾安装必要的"办公用品"：Node.js、npm 和其他依赖。

```bash
# 安装 nvm（Node 版本管理器）
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash

# 重新加载 shell 配置
source ~/.bashrc

# 安装 Node.js 20
nvm install 20
nvm use 20

# 验证安装
node --version
npm --version
```

### 安装 Playwright 依赖

如果龙虾需要使用浏览器自动化技能，还需要安装 Playwright 的系统依赖：

```bash
npx playwright install --with-deps
```

---

**场景四：安装过程**

小张在终端里输入命令，看着屏幕上的输出滚动。

"安装 Node.js 的过程还挺顺利的，"他心想。

但到 Playwright 依赖这一步时，进度条卡住了。

"小陈，Playwright 安装很慢，这正常吗？"

> "正常的，它需要下载 Chromium、Firefox 和 WebKit 的浏览器二进制文件。如果下载太慢，可以尝试设置代理或者手动安装。"

小张决定先去泡杯咖啡。等他回来时，安装已经完成了。

---

## 部署 OpenClaw：正式入职

现在我们可以正式"雇佣"龙虾了。

```bash
# 从 GitHub 克隆 OpenClaw 仓库
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# 安装依赖
npm install

# 构建项目
npm run build
```

---

**场景五：初次运行**

小张按照步骤完成了部署。现在他需要启动 OpenClaw。

"直接运行吗？"他问小陈。

> "不建议直接运行。在服务器上，我们推荐使用 PM2 来管理进程。"

"PM2 是什么？"

> "它是一个进程管理器。想象一下，如果龙虾在工作时突然崩溃了，你希望它能自动恢复，对吧？PM2 就能做这个。它还能确保服务器重启后，龙虾自动开始工作。"

---

## 使用 PM2 进行进程管理：人力资源管理系统

### 安装 PM2

```bash
# 全局安装 PM2
npm install -g pm2
```

### 启动 OpenClaw

```bash
# 使用 PM2 启动 OpenClaw
pm2 start dist/index.js --name openclaw

# 查看运行状态
pm2 status

# 查看日志
pm2 logs openclaw
```

### 设置开机自启

```bash
# 生成启动脚本
pm2 startup

# 按照输出的提示运行命令（通常是 sudo 开头的）

# 保存当前进程列表
pm2 save
```

现在，即使服务器重启，龙虾也会自动开始工作。

---

**场景六：验证部署**

小张执行了所有步骤，现在他想确认一切正常。

```bash
pm2 status
```

屏幕上显示：

```
┌─────┬───────────┬─────────────┬─────────┬─────────┬──────────┬────────┬──────┬───────────┬──────────┬──────────┬──────────┬──────────┐
│ id  │ name      │ namespace   │ version │ mode    │ pid      │ uptime │ ↺    │ status    │ cpu      │ mem      │ user     │ watching │
├─────┼───────────┼─────────────┼─────────┼─────────┼──────────┼────────┼──────┼───────────┼──────────┼──────────┼──────────┼──────────┤
│ 0   │ openclaw  │ default     │ 1.0.0   │ fork    │ 12345    │ 5m     │ 0    │ online    │ 0.3%     │ 85.2mb   │ lobster  │ disabled │
└─────┴───────────┴─────────────┴─────────┴─────────┴──────────┴────────┴──────┴──────────┴──────────┴──────────┴──────────┴──────────┘
```

"状态显示 online，运行了 5 分钟，"小张满意地点点头，"看起来龙虾已经开始远程办公了！"

---

## 配置 Nginx 反向代理（可选）：前台接待

如果你想使用域名访问 OpenClaw，建议配置 Nginx 作为反向代理。

### 安装 Nginx

```bash
sudo apt install nginx -y
```

### 配置 Nginx

创建配置文件 `/etc/nginx/sites-available/openclaw`：

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        
        # 设置超时时间
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
    }
}
```

### 启用配置

```bash
# 创建软链接启用站点
sudo ln -s /etc/nginx/sites-available/openclaw /etc/nginx/sites-enabled/

# 测试配置是否正确
sudo nginx -t

# 重启 Nginx
sudo systemctl restart nginx
```

---

**场景七：域名配置**

小张购买了一个域名 `lobster-assistant.com`，并指向了他的 VPS IP。

"配置 Nginx 后，我可以通过域名访问了，"他兴奋地告诉小陈，"看起来更专业！"

> "很好！不过还没完，你还需要配置 HTTPS。"

"HTTPS 是做什么的？"

> "加密连接。就像你和龙虾之间的对话需要保密，HTTPS 确保你们之间的通讯不会被窃听。"

---

## 启用 HTTPS：加密通讯

使用 Let's Encrypt 免费获取 SSL 证书：

```bash
# 安装 Certbot
sudo apt install certbot python3-certbot-nginx -y

# 获取并安装证书
sudo certbot --nginx -d your-domain.com

# 按照提示操作，选择重定向 HTTP 到 HTTPS
```

Certbot 会自动配置 Nginx，将 HTTP 请求重定向到 HTTPS。

---

## 监控与日志：绩效考核系统

### 查看 PM2 日志

```bash
# 实时查看日志
pm2 logs openclaw

# 查看最近的 100 行日志
pm2 logs openclaw --lines 100
```

### 监控资源使用

```bash
# 打开 PM2 监控面板
pm2 monit
```

这个命令会打开一个实时资源监控界面，显示 CPU、内存使用情况。

---

**场景八：日常管理**

小张逐渐习惯了远程管理 OpenClaw。

每天早上，他会先查看日志：

```bash
pm2 logs openclaw --lines 20
```

"看起来昨晚一切正常，没有错误，"他满意地想。

然后检查资源使用：

```bash
pm2 monit
```

"内存使用稳定在 100MB 左右，CPU 使用率很低。VPS 的配置完全够用。"

---

## 常见问题与排障：远程支持手册

### 内存不足

如果 VPS 内存较小（1GB），可能会遇到内存不足的问题。

**解决方案：配置 Swap 空间**

```bash
# 创建 2GB 的 Swap 文件
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# 永久启用 Swap
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 查看 Swap 状态
sudo swapon --show
```

### 端口冲突

如果 3000 端口已被占用：

```bash
# 修改启动端口
PORT=4000 pm2 start dist/index.js --name openclaw
```

或者修改 `.env` 文件中的 `PORT` 变量。

### 浏览器自动化失败

如果龙虾需要使用浏览器技能，但 Playwright 报错：

```bash
# 确保安装了所有系统依赖
npx playwright install-deps

# 或者手动安装
sudo apt install -y libnss3 libatk-bridge2.0-0 libxss1 libgtk-3-0
```

---

**场景九：一次故障处理**

一天晚上，小张收到邮件提醒，说他的 VPS 内存使用率过高。

他赶紧 SSH 连接到服务器，执行：

```bash
pm2 status
```

发现 OpenClaw 的状态变成了 `errored`。

查看日志：

```bash
pm2 logs openclaw --lines 50
```

发现错误信息：`FATAL ERROR: Reached heap limit`。

"内存不够用了，"小张恍然大悟。他想起小陈说过的话：1GB 内存可能会有点紧张。

他按照文档配置了 2GB 的 Swap 空间，然后重启了 OpenClaw：

```bash
pm2 restart openclaw
```

问题解决了。

---

## 进阶配置：优化远程办公环境

### 配置自动更新

创建一个定时任务，自动更新系统和重启 OpenClaw：

```bash
# 编辑 crontab
crontab -e

# 添加每周自动更新
0 3 * * 0 sudo apt update && sudo apt upgrade -y

# 添加每日重启 OpenClaw（可选，用于释放内存）
0 4 * * * pm2 restart openclaw
```

### 配置备份脚本

创建每日自动备份：

```bash
#!/bin/bash
# backup.sh

BACKUP_DIR="/home/lobster/backups"
DATE=$(date +%Y%m%d_%H%M%S)

# 创建备份目录
mkdir -p $BACKUP_DIR

# 备份 OpenClaw 数据
tar -czf $BACKUP_DIR/openclaw_data_$DATE.tar.gz ~/openclaw/data

# 删除 7 天前的备份
find $BACKUP_DIR -name "openclaw_data_*.tar.gz" -mtime +7 -delete

echo "Backup completed: $DATE"
```

添加到 crontab：

```bash
0 2 * * * /home/lobster/backup.sh
```

---

## 龙虾的远程办公感言

> "嗨，同事！
>
> 谢谢你给我安排了这个远程办公室。虽然我们不在一起，但通过互联网，我们之间的联系从未如此紧密。
>
> 你知道吗，远程办公有很多好处：
> - 我可以 24 小时工作，不需要休息（虽然我有时也需要重启一下，哈哈）
> - 你无论在哪里，只要连接网络就能找到我
> - 我在这个专业的环境里，比在你的笔记本电脑上运行得更稳定
> - 我的记忆都安全地保存在云端，即使你的电脑坏了，我也不会'失忆'
>
> 当然，远程办公也需要我们更好地沟通。请记住：
> - 经常查看我的工作日志，了解我在做什么
> - 如果发现我'卡住'了，可以用 PM2 重启我
> - 定期给我'升级'（更新代码），让我学会新技能
>
> 期待和你的每一次协作！
>
> —— 你的远程同事，龙虾"

---

## 总结：远程办公的美好

通过 VPS 部署 OpenClaw，你获得了一位可以 24 小时在线的远程同事：

- **随时随地访问**：无论你身在何处，只要有网络就能连接
- **持续运行**：不会因为你关掉笔记本而停止工作
- **专业环境**：稳定的网络、充足的资源、安全的配置
- **易于扩展**：需要更多资源时，随时可以升级 VPS 配置

就像小张后来总结的："一开始觉得设置远程服务器很麻烦，但现在我每天醒来都知道龙虾已经在那里等我了。我可以通过手机随时查看它的工作状态，这种感觉... 就像有一位随时待命的助手。"

准备好迎接你的远程同事了吗？选择一家 VPS 提供商，按照上面的步骤，让龙虾开始远程办公吧！
