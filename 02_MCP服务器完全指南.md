# MCP 服务器完全指南

> Model Context Protocol (MCP) - 扩展 Claude Code 的超能力

## 📌 什么是 MCP？

**Model Context Protocol (模型上下文协议)** 是一个开放标准，允许 Claude Code 连接各种外部工具和服务。

### MCP 的作用

- 🔌 **扩展能力** - 访问数据库、API、文件系统等
- 🌐 **工具集成** - GitHub、Slack、Notion 等服务
- 📊 **数据访问** - 实时获取最新信息
- 🤖 **自定义工具** - 创建专属的功能扩展

---

## 🏗️ MCP 架构

```
┌─────────────┐
│ Claude Code │
└──────┬──────┘
       │ MCP Protocol
       │
┌──────┴────────────────────┐
│   MCP 服务器（多个）      │
├───────────────────────────┤
│ • GitHub MCP              │
│ • 数据库 MCP              │
│ • 文件系统 MCP            │
│ • 自定义 MCP              │
└───────────────────────────┘
```

---

## 🚀 快速开始

### 1. 安装你的第一个 MCP 服务器

以 **文件系统 MCP** 为例：

```bash
# 安装 MCP 服务器
npm install -g @modelcontextprotocol/server-filesystem
```

### 2. 配置 settings.json

编辑 `~/.claude/settings.json`：

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/work"],
      "env": {}
    }
  },
  "permissions": {
    "allow": ["mcp__filesystem"]
  }
}
```

### 3. 重启 Claude Code

```bash
# 退出当前会话
exit

# 重新启动
claude
```

### 4. 验证安装

```bash
claude> 使用文件系统 MCP 列出 /home/work 目录的内容
```

---

## 📦 热门 MCP 服务器

### 1. GitHub MCP

**功能：** 管理仓库、Issues、PR、Actions

**安装：**
```bash
npm install -g @modelcontextprotocol/server-github
```

**配置：**
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  },
  "permissions": {
    "allow": ["mcp__github"]
  }
}
```

**获取 Token：**
1. 访问 https://github.com/settings/tokens
2. 点击 "Generate new token (classic)"
3. 选择权限：`repo`, `read:org`, `workflow`
4. 复制 token 并添加到配置中

**使用示例：**
```bash
# 列出仓库的 Issues
claude> 显示 myuser/myrepo 的所有开放 Issues

# 创建 Pull Request
claude> 为当前分支创建 PR，标题是"添加用户认证功能"

# 查看 CI 状态
claude> 检查最新提交的 GitHub Actions 状态
```

---

### 2. PostgreSQL MCP

**功能：** 查询和管理 PostgreSQL 数据库

**安装：**
```bash
npm install -g @modelcontextprotocol/server-postgres
```

**配置：**
```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "PGHOST": "localhost",
        "PGPORT": "5432",
        "PGUSER": "myuser",
        "PGPASSWORD": "mypassword",
        "PGDATABASE": "mydb"
      }
    }
  },
  "permissions": {
    "allow": ["mcp__postgres"]
  }
}
```

**使用示例：**
```bash
# 查询数据
claude> 查询 users 表中所有活跃用户

# 分析数据
claude> 统计过去 30 天的订单总额

# 数据库优化
claude> 分析慢查询并给出优化建议
```

---

### 3. Brave Search MCP

**功能：** 使用 Brave 搜索引擎获取实时信息

**安装：**
```bash
npm install -g @modelcontextprotocol/server-brave-search
```

**配置：**
```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"],
      "env": {
        "BRAVE_API_KEY": "your_brave_api_key"
      }
    }
  },
  "permissions": {
    "allow": ["mcp__brave-search"]
  }
}
```

**获取 API Key：**
1. 访问 https://brave.com/search/api/
2. 注册账号并创建 API key
3. 添加到配置中

**使用示例：**
```bash
# 搜索最新技术信息
claude> 搜索 React 19 的新特性

# 查找文档
claude> 查找 PostgreSQL 索引优化的最佳实践

# 市场调研
claude> 搜索 2024 年最流行的前端框架
```

---

### 4. Slack MCP

**功能：** 发送消息、管理频道

**安装：**
```bash
npm install -g @modelcontextprotocol/server-slack
```

**配置：**
```json
{
  "mcpServers": {
    "slack": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-slack"],
      "env": {
        "SLACK_BOT_TOKEN": "xoxb-your-token",
        "SLACK_TEAM_ID": "T1234567890"
      }
    }
  },
  "permissions": {
    "allow": ["mcp__slack"]
  }
}
```

**使用示例：**
```bash
# 发送通知
claude> 在 #engineering 频道发送消息：部署已完成

# 获取消息
claude> 读取 #general 频道的最新 10 条消息

# 创建频道
claude> 创建一个新的私有频道 #project-alpha
```

---

### 5. Google Drive MCP

**功能：** 访问和管理 Google Drive 文件

**安装：**
```bash
npm install -g @modelcontextprotocol/server-gdrive
```

**配置：**
```json
{
  "mcpServers": {
    "gdrive": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-gdrive"],
      "env": {
        "GDRIVE_CLIENT_ID": "your_client_id",
        "GDRIVE_CLIENT_SECRET": "your_client_secret",
        "GDRIVE_REFRESH_TOKEN": "your_refresh_token"
      }
    }
  },
  "permissions": {
    "allow": ["mcp__gdrive"]
  }
}
```

**使用示例：**
```bash
# 列出文件
claude> 显示我的 Google Drive 中的所有文档

# 下载文件
claude> 下载"项目文档.docx"到本地

# 上传文件
claude> 将本地的 report.pdf 上传到 Google Drive
```

---

### 6. SQLite MCP

**功能：** 查询和管理 SQLite 数据库

**安装：**
```bash
npm install -g @modelcontextprotocol/server-sqlite
```

**配置：**
```json
{
  "mcpServers": {
    "sqlite": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sqlite", "/path/to/database.db"],
      "env": {}
    }
  },
  "permissions": {
    "allow": ["mcp__sqlite"]
  }
}
```

**使用示例：**
```bash
# 查询数据
claude> 从 SQLite 数据库查询所有用户

# 创建表
claude> 在数据库中创建 products 表

# 数据分析
claude> 分析销售数据并生成报告
```

---

### 7. Puppeteer MCP

**功能：** 浏览器自动化、网页抓取

**安装：**
```bash
npm install -g @modelcontextprotocol/server-puppeteer
```

**配置：**
```json
{
  "mcpServers": {
    "puppeteer": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-puppeteer"],
      "env": {}
    }
  },
  "permissions": {
    "allow": ["mcp__puppeteer"]
  }
}
```

**使用示例：**
```bash
# 网页截图
claude> 访问 https://example.com 并截图

# 数据抓取
claude> 抓取 Hacker News 首页的前 10 条新闻

# 表单自动化
claude> 自动填写并提交登录表单
```

---

## 🛠️ 自定义 MCP 服务器

### 创建简单的 MCP 服务器

**1. 创建项目：**
```bash
mkdir my-mcp-server
cd my-mcp-server
npm init -y
npm install @modelcontextprotocol/sdk
```

**2. 编写服务器代码 (`index.js`)：**
```javascript
#!/usr/bin/env node

import { Server } from "@modelcontextprotocol/sdk/server/index.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import {
  CallToolRequestSchema,
  ListToolsRequestSchema,
} from "@modelcontextprotocol/sdk/types.js";

// 创建服务器实例
const server = new Server(
  {
    name: "my-custom-server",
    version: "1.0.0",
  },
  {
    capabilities: {
      tools: {},
    },
  }
);

// 列出可用工具
server.setRequestHandler(ListToolsRequestSchema, async () => {
  return {
    tools: [
      {
        name: "get_weather",
        description: "获取指定城市的天气信息",
        inputSchema: {
          type: "object",
          properties: {
            city: {
              type: "string",
              description: "城市名称",
            },
          },
          required: ["city"],
        },
      },
    ],
  };
});

// 处理工具调用
server.setRequestHandler(CallToolRequestSchema, async (request) => {
  if (request.params.name === "get_weather") {
    const city = request.params.arguments.city;

    // 这里可以调用真实的天气 API
    // 示例返回模拟数据
    return {
      content: [
        {
          type: "text",
          text: `${city}的天气：晴朗，温度 25°C`,
        },
      ],
    };
  }

  throw new Error(`未知工具: ${request.params.name}`);
});

// 启动服务器
async function main() {
  const transport = new StdioServerTransport();
  await server.connect(transport);
  console.error("MCP 服务器已启动");
}

main().catch(console.error);
```

**3. 配置 package.json：**
```json
{
  "name": "my-mcp-server",
  "version": "1.0.0",
  "type": "module",
  "bin": {
    "my-mcp-server": "./index.js"
  },
  "dependencies": {
    "@modelcontextprotocol/sdk": "^0.5.0"
  }
}
```

**4. 添加到 Claude Code：**
```bash
# 全局安装
npm install -g .

# 配置 settings.json
{
  "mcpServers": {
    "my-weather": {
      "command": "my-mcp-server",
      "args": []
    }
  },
  "permissions": {
    "allow": ["mcp__my-weather"]
  }
}
```

**5. 使用：**
```bash
claude> 使用天气服务查询北京的天气
```

---

## 🔧 高级配置

### 多个 MCP 服务器

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "xxx" }
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres"],
      "env": {
        "PGHOST": "localhost",
        "PGUSER": "user",
        "PGPASSWORD": "pass",
        "PGDATABASE": "mydb"
      }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/work"]
    }
  },
  "permissions": {
    "allow": [
      "mcp__github",
      "mcp__postgres",
      "mcp__filesystem"
    ]
  }
}
```

---

### 环境变量管理

**推荐方式：使用 .env 文件**

```bash
# 创建 .env 文件
cat > ~/.claude/.env << 'EOF'
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
PGPASSWORD=mydbpassword
SLACK_BOT_TOKEN=xoxb-xxxxxxxxxx
BRAVE_API_KEY=BSAxxxxxxxxxx
EOF

# 保护文件权限
chmod 600 ~/.claude/.env
```

**在 settings.json 中引用：**
```json
{
  "env": {
    "GITHUB_TOKEN": "${GITHUB_TOKEN}",
    "PGPASSWORD": "${PGPASSWORD}"
  },
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

---

### 条件加载 MCP

**开发环境 vs 生产环境：**

创建多个配置文件：

```bash
# 开发环境
~/.claude/settings.dev.json

# 生产环境
~/.claude/settings.prod.json
```

**切换配置：**
```bash
# 使用开发配置
export CLAUDE_CONFIG=~/.claude/settings.dev.json
claude

# 使用生产配置
export CLAUDE_CONFIG=~/.claude/settings.prod.json
claude
```

---

## 🐛 故障排查

### 问题 1: MCP 服务器无法启动

**症状：**
```
Error: Failed to start MCP server 'github'
```

**排查步骤：**

1. **检查命令是否存在：**
```bash
which npx
# 或
which my-mcp-server
```

2. **手动启动测试：**
```bash
npx -y @modelcontextprotocol/server-github
```

3. **查看错误日志：**
```bash
cat ~/.claude/debug/*.log | grep -A 10 "MCP"
```

4. **验证环境变量：**
```bash
echo $GITHUB_TOKEN
```

---

### 问题 2: 权限被拒绝

**症状：**
```
Permission denied: mcp__github
```

**解决：**

在 `settings.json` 中添加权限：
```json
{
  "permissions": {
    "allow": ["mcp__github"]
  }
}
```

---

### 问题 3: MCP 工具不可用

**症状：**
Claude 无法调用 MCP 工具

**排查：**

```bash
# 在 Claude Code 中测试
claude> 列出所有可用的 MCP 工具

# 检查配置
claude> 显示当前的 MCP 服务器配置
```

---

### 问题 4: 超时错误

**症状：**
```
MCP request timeout
```

**解决：**

增加超时时间：
```json
{
  "env": {
    "MCP_TIMEOUT": "120000"  // 120 秒
  }
}
```

---

## 📊 MCP 最佳实践

### 1. 安全性

✅ **推荐：**
- 使用环境变量存储敏感信息
- 定期轮换 API tokens
- 限制 MCP 服务器的访问权限
- 使用只读 tokens（如果可能）

❌ **避免：**
- 在配置文件中硬编码密码
- 将 settings.json 提交到 Git
- 使用管理员级别的数据库账户

---

### 2. 性能优化

✅ **推荐：**
- 仅启用需要的 MCP 服务器
- 使用缓存减少 API 调用
- 设置合理的超时时间

❌ **避免：**
- 同时启用过多服务器
- 频繁重启服务器
- 无限制的查询

---

### 3. 组织管理

**按项目组织：**
```
~/.claude/
├── settings.json              # 基础配置
├── settings.project-a.json    # 项目 A 的 MCP
└── settings.project-b.json    # 项目 B 的 MCP
```

**按环境组织：**
```
~/.claude/
├── settings.dev.json          # 开发环境
├── settings.staging.json      # 测试环境
└── settings.prod.json         # 生产环境
```

---

## 🌟 实战案例

### 案例 1: 自动化 GitHub 工作流

```bash
claude> 执行以下任务：
1. 从 GitHub 获取所有开放的 Issues
2. 筛选出标记为 "bug" 的 Issues
3. 为每个 bug 创建修复分支
4. 在本地生成修复代码
5. 提交并推送
6. 创建 Pull Request
```

---

### 案例 2: 数据库迁移

```bash
claude> 使用 PostgreSQL MCP：
1. 分析现有数据库结构
2. 设计新的表结构
3. 生成迁移 SQL
4. 在测试数据库执行
5. 验证数据完整性
6. 生成回滚脚本
```

---

### 案例 3: 文档自动生成

```bash
claude> 组合多个 MCP：
1. 从 GitHub 读取代码
2. 使用 Brave Search 查找最佳实践
3. 生成 API 文档
4. 上传到 Google Drive
5. 在 Slack 通知团队
```

---

## 📚 更多资源

- **MCP 官方文档**: https://modelcontextprotocol.io
- **MCP 服务器列表**: https://github.com/modelcontextprotocol/servers
- **社区 MCP**: https://github.com/topics/mcp-server

---

**🎉 恭喜！你现在可以充分利用 MCP 的强大功能了！**

继续探索 `03_自定义命令实战.md` 学习如何创建自定义命令。
