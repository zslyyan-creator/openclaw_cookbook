# 配置示例大全：找到适合你的"人格配方"

> **本章故事**：想象 OpenClaw 是一位千面助手，可以根据你的需求变换不同的"人格"。本章提供了多种现成的"人格配方"，你可以直接复制使用，或根据自己的需求调整。

## 如何使用本章

每个示例都包含：
- **适用人群**：谁适合用这个配置
- **核心特性**：这个配置的特点
- **完整配置**：可以直接复制使用的代码
- **使用说明**：如何部署和调整

---

## 示例 1：极简主义者

**适用人群**：初学者、偶尔使用者、喜欢简洁的人

**核心特性**：只有最基本的配置，没有冗余

```json
{
  "version": "1.0",
  "identity": {
    "name": "你的名字",
    "email": "your@email.com"
  },
  "workspace": {
    "default_path": "~/projects"
  }
}
```

**使用说明**：
```bash
# 1. 创建配置目录
mkdir -p ~/.openclaw

# 2. 保存配置
cat > ~/.openclaw/openclaw.json << 'EOF'
{
  "version": "1.0",
  "identity": {
    "name": "张三",
    "email": "zhangsan@example.com"
  },
  "workspace": {
    "default_path": "~/projects"
  }
}
EOF

# 3. 验证
openclaw config validate
```

---

## 示例 2：全栈开发者

**适用人群**：前后端都做的开发者、技术博主

**核心特性**：完整开发环境、自动化钩子、多语言支持

```json
{
  "version": "1.0",
  "identity": {
    "name": "李四",
    "email": "lisi@fullstack.dev",
    "username": "lisi_dev",
    "bio": "热爱技术的全栈开发者"
  },
  "workspace": {
    "default_path": "~/workspace",
    "editor": "cursor",
    "editor_args": ["--new-window"],
    "auto_open": true,
    "auto_init": true,
    "hooks": {
      "pre_init": "echo '🦞 正在初始化项目...'",
      "post_init": [
        "if [ -f package.json ]; then npm install; fi",
        "if [ -f requirements.txt ]; then pip install -r requirements.txt; fi",
        "if [ -f Cargo.toml ]; then cargo build; fi",
        "git init 2>/dev/null || true",
        "git add . 2>/dev/null || true",
        "git commit -m 'Initial commit' 2>/dev/null || true",
        "echo '✓ 项目初始化完成'"
      ],
      "on_error": "notify-send 'OpenClaw 错误' '请检查终端输出'"
    },
    "exclude": [
      "node_modules",
      ".git",
      "dist",
      "build",
      "__pycache__",
      "*.pyc",
      "target",
      "*.log",
      ".DS_Store",
      ".next",
      ".nuxt"
    ]
  },
  "cli": {
    "theme": "dracula",
    "verbose": false,
    "pagination": true
  }
}
```

**配套 shell 函数**：
```bash
# 添加到 ~/.bashrc 或 ~/.zshrc

# 快速创建新项目
newproject() {
  local name=$1
  local type=$2
  
  cd ~/workspace
  
  case $type in
    node|js)
      openclaw init $name --template nodejs
      ;;
    python|py)
      openclaw init $name --template python
      ;;
    rust|rs)
      openclaw init $name --template rust
      ;;
    *)
      openclaw init $name
      ;;
  esac
  
  cd $name
}
```

---

## 示例 3：企业级多 Profile 配置

**适用人群**：在公司和个人项目间频繁切换的开发者

**核心特性**：清晰的身份分离、自动切换、安全检查

```json
{
  "version": "1.0",
  "identity": {
    "name": "王五",
    "email": "wangwu@personal.dev"
  },
  "workspace": {
    "default_path": "~/personal-projects",
    "editor": "vscode",
    "auto_open": true
  },
  "profiles": {
    "work": {
      "identity": {
        "name": "王五",
        "email": "wangwu@bigcorp.com",
        "username": "wangwu-bigcorp"
      },
      "workspace": {
        "default_path": "~/work-projects",
        "editor": "vscode",
        "hooks": {
          "pre_init": "echo '检查 VPN 连接...' && check-vpn || exit 1",
          "post_init": [
            "npm install",
            "npm run security:audit",
            "git init",
            "git-secrets --install"
          ]
        },
        "exclude": [
          "node_modules",
          "dist",
          "coverage",
          ".env",
          ".env.local",
          ".env.production"
        ]
      },
      "cli": {
        "theme": "corporate",
        "verbose": false
      }
    },
    "personal": {
      "identity": {
        "name": "Alex Wang",
        "email": "alex@opensource.dev",
        "username": "alexwang_dev"
      },
      "workspace": {
        "default_path": "~/personal-projects",
        "editor": "cursor",
        "hooks": {
          "post_init": [
            "npm install",
            "git init",
            "git add .",
            "git commit -m '🎉 Initial commit'"
          ]
        }
      },
      "cli": {
        "theme": "dracula",
        "verbose": true
      }
    },
    "freelance": {
      "identity": {
        "name": "W. Wang",
        "email": "contact@wangwu.dev",
        "username": "wangwu-freelance"
      },
      "workspace": {
        "default_path": "~/clients",
        "editor": "vscode",
        "hooks": {
          "post_init": [
            "npm install",
            "git init",
            "echo '# Client Project' > README.md"
          ]
        }
      }
    }
  }
}
```

**配套项目级配置**（工作项目）：
```json
// ~/work-projects/secret-sauce/.openclaw.json
{
  "profile": "work",
  "workspace": {
    "hooks": {
      "pre_commit": "npm run lint && npm test && npm run security:check"
    }
  }
}
```

**配套项目级配置**（个人博客）：
```json
// ~/personal-projects/blog/.openclaw.json
{
  "profile": "personal",
  "workspace": {
    "default_path": ".",
    "hooks": {
      "post_init": "npm run dev"
    }
  }
}
```

---

## 示例 4：开源贡献者

**适用人群**：活跃的开源贡献者、维护者

**核心特性**：GitHub 集成、多仓库管理、贡献流程自动化

```json
{
  "version": "1.0",
  "identity": {
    "name": "陈开源",
    "email": "opensource@chen.dev",
    "username": "chen-opensource",
    "bio": "开源爱好者 | 多个项目的贡献者和维护者"
  },
  "workspace": {
    "default_path": "~/opensource",
    "editor": "cursor",
    "auto_open": true,
    "hooks": {
      "post_init": [
        "echo '🦞 正在设置开源项目...'",
        "if [ -f package.json ]; then npm install; fi",
        "git remote add upstream 2>/dev/null || true",
        "echo '✓ 完成！记得设置 upstream 地址'"
      ]
    },
    "exclude": [
      "node_modules",
      "dist",
      "build",
      ".git",
      "*.log",
      "coverage"
    ]
  },
  "cli": {
    "theme": "github-dark",
    "verbose": true
  },
  "profiles": {
    "react-contrib": {
      "workspace": {
        "default_path": "~/opensource/react",
        "hooks": {
          "post_init": [
            "yarn install",
            "yarn build",
            "echo '✓ React 开发环境就绪'"
          ]
        }
      }
    },
    "vue-contrib": {
      "workspace": {
        "default_path": "~/opensource/vue",
        "editor": "vscode"
      }
    }
  }
}
```

**配套贡献脚本**：
```bash
# ~/bin/oss-contrib.sh

PROJECT=$1

cd ~/opensource

if [ ! -d "$PROJECT" ]; then
  echo "🦞 克隆 $PROJECT..."
  git clone "https://github.com/yourusername/$PROJECT.git"
  cd $PROJECT
  git remote add upstream "https://github.com/original/$PROJECT.git"
else
  cd $PROJECT
  echo "🦞 同步 upstream..."
  git fetch upstream
  git checkout main
  git merge upstream/main
fi

echo "✓ 准备就绪，可以开始贡献了！"
```

---

## 示例 5：DevOps / SRE 工程师

**适用人群**：运维工程师、云平台管理员

**核心特性**：多环境管理、自动化部署、监控集成

```json
{
  "version": "1.0",
  "identity": {
    "name": "赵运维",
    "email": "ops@company.com",
    "username": "zhao-ops"
  },
  "workspace": {
    "default_path": "~/ops-projects",
    "editor": "vim",
    "auto_open": false,
    "hooks": {
      "pre_init": "echo '检查 kubectl 连接...' && kubectl cluster-info >/dev/null 2>&1 || exit 1",
      "post_init": [
        "echo '✓ K8s 连接正常'",
        "if [ -f terraform/main.tf ]; then cd terraform && terraform init; fi"
      ],
      "on_error": "slack-notify 'OpenClaw Error' '配置初始化失败'"
    },
    "exclude": [
      ".terraform",
      "*.tfstate*",
      ".env",
      "secrets",
      "*.pem",
      "*.key"
    ]
  },
  "cli": {
    "theme": "monokai",
    "verbose": true,
    "no_color": false
  },
  "profiles": {
    "staging": {
      "workspace": {
        "hooks": {
          "pre_command": "export KUBECONFIG=~/.kube/staging-config"
        }
      }
    },
    "production": {
      "workspace": {
        "hooks": {
          "pre_command": "export KUBECONFIG=~/.kube/prod-config && echo '⚠️  正在操作生产环境！'",
          "post_command": "slack-notify 'Production Change' '执行了: $OPENCLAW_LAST_COMMAND'"
        }
      }
    }
  }
}
```

---

## 示例 6：学生 / 初学者

**适用人群**：编程学生、初学者、实验性质的学习者

**核心特性**：简单易懂、教学友好、鼓励探索

```json
{
  "version": "1.0",
  "identity": {
    "name": "林学习",
    "email": "student@school.edu"
  },
  "workspace": {
    "default_path": "~/learning",
    "editor": "vscode",
    "auto_open": true,
    "auto_init": true,
    "hooks": {
      "post_init": [
        "echo '🎉 新项目创建成功！'",
        "echo '💡 提示: 运行 openclaw help 查看可用命令'",
        "if [ -f README.md ]; then cat README.md | head -20; fi"
      ]
    },
    "exclude": [
      "node_modules",
      "__pycache__",
      "*.pyc",
      ".DS_Store"
    ]
  },
  "cli": {
    "theme": "light",
    "verbose": true,
    "show_tips": true
  }
}
```

---

## 示例 7：写作 / 内容创作者

**适用人群**：技术博主、文档写作者、内容创作者

**核心特性**：文档工具集成、Markdown 支持、发布流程

```json
{
  "version": "1.0",
  "identity": {
    "name": "刘写作",
    "email": "writer@techblog.com",
    "username": "techwriter_liu",
    "bio": "技术写作者 | 分享编程知识"
  },
  "workspace": {
    "default_path": "~/writing",
    "editor": "cursor",
    "auto_open": true,
    "hooks": {
      "post_init": [
        "echo '📝 写作项目已创建'",
        "echo ' Frontmatter 模板:'",
        "echo '---'",
        "echo 'title: 文章标题'",
        "echo 'date: $(date +%Y-%m-%d)'",
        "echo 'author: 刘写作'",
        "echo '---'"
      ]
    },
    "exclude": [
      "node_modules",
      "dist",
      "public",
      ".cache"
    ]
  },
  "cli": {
    "theme": "paper",
    "verbose": false
  }
}
```

---

## 示例 8：数据科学家

**适用人群**：数据分析师、ML 工程师、研究者

**核心特性**：Jupyter 集成、Python 优化、数据目录管理

```json
{
  "version": "1.0",
  "identity": {
    "name": "孙数据",
    "email": "data@research.lab",
    "username": "data-scientist-sun"
  },
  "workspace": {
    "default_path": "~/data-science",
    "editor": "vscode",
    "auto_open": true,
    "hooks": {
      "post_init": [
        "python -m venv venv",
        "source venv/bin/activate && pip install jupyter pandas numpy matplotlib",
        "echo '✓ 数据科学环境就绪'",
        "echo '💡 启动 Jupyter: jupyter notebook'"
      ]
    },
    "exclude": [
      "venv",
      ".venv",
      "__pycache__",
      "*.pyc",
      "data/raw",
      "*.csv",
      "*.parquet",
      ".ipynb_checkpoints"
    ]
  },
  "cli": {
    "theme": "dark",
    "verbose": true
  }
}
```

---

## 示例 9：环境变量配置模板

**适用人群**：CI/CD 工程师、自动化脚本编写者

**核心特性**：纯环境变量驱动、无状态、可复现

```bash
#!/bin/bash
# ci-openclaw-env.sh
# 在 CI/CD 环境中使用

# 身份设置
export OPENCLAW_IDENTITY_NAME="CI Runner"
export OPENCLAW_IDENTITY_EMAIL="ci@company.com"

# 工作空间
export OPENCLAW_WORKSPACE_PATH="/tmp/build"
export OPENCLAW_WORKSPACE_AUTO_OPEN="false"
export OPENCLAW_WORKSPACE_EDITOR="vim"

# CLI 设置
export OPENCLAW_CLI_VERBOSE="true"
export OPENCLAW_CLI_NO_COLOR="true"

# 验证
echo "🦞 OpenClaw CI 环境已配置"
openclaw config validate || exit 1
```

---

## 示例 10：完整的排除规则参考

**适用于所有项目类型**：

```json
{
  "workspace": {
    "exclude": [
      // 版本控制
      ".git",
      ".svn",
      ".hg",
      
      // 依赖目录
      "node_modules",
      "vendor",
      ".venv",
      "venv",
      
      // 构建输出
      "dist",
      "build",
      "out",
      "target",
      ".next",
      ".nuxt",
      
      // 缓存和临时文件
      "__pycache__",
      "*.pyc",
      "*.pyo",
      ".pytest_cache",
      ".mypy_cache",
      ".eslintcache",
      "*.log",
      ".DS_Store",
      "Thumbs.db",
      
      // 测试和覆盖率
      "coverage",
      ".nyc_output",
      
      // 环境文件（安全）
      ".env",
      ".env.local",
      ".env.*.local",
      
      // IDE
      ".idea",
      ".vscode",
      "*.swp",
      "*.swo",
      "*~"
    ]
  }
}
```

---

## 如何选择适合你的配置

### 决策树

```
你是哪种类型的用户？
│
├─ 刚开始使用 OpenClaw
│  └─→ 使用【示例 1：极简主义者】
│
├─ 专业开发者
│  ├─ 公司 + 个人项目
│  │  └─→ 使用【示例 3：企业级多 Profile】
│  │
│  └─ 只做一种类型项目
│     └─→ 使用【示例 2：全栈开发者】
│
├─ 活跃的开源贡献者
│  └─→ 使用【示例 4：开源贡献者】
│
├─ DevOps / 运维
│  └─→ 使用【示例 5：DevOps / SRE】
│
├─ 学生 / 初学者
│  └─→ 使用【示例 6：学生】
│
└─ 特定领域专家
   ├─ 数据科学 → 【示例 8：数据科学家】
   └─ 内容创作 → 【示例 7：写作 / 内容创作者】
```

---

## 小结

本章提供了 10 个完整的配置示例，涵盖：

| 示例 | 适用场景 | 复杂度 |
|-----|---------|-------|
| 极简主义 | 新手入门 | ⭐ |
| 全栈开发 | 日常开发 | ⭐⭐ |
| 企业多 Profile | 工作/个人分离 | ⭐⭐⭐ |
| 开源贡献 | 开源社区 | ⭐⭐ |
| DevOps | 运维自动化 | ⭐⭐⭐ |
| 学生 | 学习成长 | ⭐ |
| 内容创作 | 写作发布 | ⭐⭐ |
| 数据科学 | ML/数据分析 | ⭐⭐ |
| 环境变量 | CI/CD | ⭐⭐ |
| 排除规则 | 通用参考 | ⭐ |

选择一个最接近你需求的示例，复制后根据自己的实际情况调整。记住：配置是为你服务的，不是束缚你的。随着使用经验的积累，你会逐渐找到最适合自己的"人格配方"。
