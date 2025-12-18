# Claude Code 目录结构完全指南

> 最后更新：2025-12-09

## 📚 目录概览

```
~/.claude/
├── settings.json              # 核心配置文件
├── CLAUDE.md                  # 全局用户指令
├── history.jsonl              # 对话历史记录
├── commands/                  # 斜杠命令（Slash Commands）
├── agents/                    # 自定义代理（Custom Agents）
├── output-styles/             # 输出样式定义
├── plugins/                   # 插件管理
├── projects/                  # 项目特定配置
├── todos/                     # 任务列表数据
├── file-history/              # 文件编辑历史
├── session-env/               # 会话环境数据
├── plans/                     # 计划模式方案
├── debug/                     # 调试信息
├── backup/                    # 配置备份
├── shell-snapshots/           # Shell 快照
├── .spec-workflow/            # 规范工作流系统
└── statsig/                   # 统计数据
```

---

## 🔧 核心配置文件

### 1. `settings.json` - 主配置文件

**作用**：控制 Claude Code 的所有行为和功能

**主要配置项**：

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",

  // 环境变量
  "env": {
    "DISABLE_TELEMETRY": "1",
    "MCP_TIMEOUT": "60000"
  },

  // 权限管理
  "permissions": {
    "allow": ["Bash", "Read", "Write", "mcp__服务器名"],
    "deny": []
  },

  // MCP 服务器配置
  "mcpServers": {
    "服务器名": {
      "command": "命令或npm包",
      "args": [],
      "env": {}
    }
  },

  // 钩子配置
  "hooks": {},

  // 输出样式
  "outputStyle": "engineer-professional",

  // 其他设置
  "includeCoAuthoredBy": false
}
```

**配置方法**：
```bash
# 方法1: 直接编辑
vi ~/.claude/settings.json

# 方法2: 使用 CLI
claude config set outputStyle "custom-style"
```

---

### 2. `CLAUDE.md` - 全局用户指令

**作用**：定义对所有项目生效的个人偏好和行为规则

**示例内容**：
```markdown
# 全局指令

## 语言偏好
Always respond in Chinese-simplified

## 编码规范
- 使用 4 空格缩进
- 遵循项目现有代码风格
- 添加必要的注释

## 禁止操作
- 不要自动执行 git push
- 修改配置文件前必须确认
```

**优先级**：全局 CLAUDE.md < 项目级 CLAUDE.md

---

## 📂 扩展配置目录

### 3. `commands/` - 斜杠命令

**作用**：存储自定义斜杠命令的提示词

**目录结构**：
```
commands/
├── my-command.md           # 顶级命令 /my-command
└── namespace/              # 命名空间
    ├── cmd1.md            # /namespace:cmd1
    └── cmd2.md            # /namespace:cmd2
```

**创建命令**：

1. 创建 markdown 文件：
```bash
cat > ~/.claude/commands/review.md << 'EOF'
请对当前更改进行代码审查，重点检查：
1. 代码质量和可读性
2. 潜在的 bug 和边界情况
3. 性能问题
4. 安全隐患

给出具体的改进建议。
EOF
```

2. 使用命令：
```bash
claude> /review
```

**命名规范**：
- 文件名即命令名（不含 .md 后缀）
- 支持命名空间：`namespace/command.md` → `/namespace:command`
- 推荐使用小写和连字符

---

### 4. `agents/` - 自定义代理

**作用**：创建专用领域的智能代理

**标准结构**：
```
agents/
└── 代理名/
    ├── agent.md              # 主代理提示词
    ├── common/              # 通用子代理
    │   └── system.md
    └── plan/                # 计划模式代理
        └── planner.md
```

**示例 - 创建测试代理**：

```bash
mkdir -p ~/.claude/agents/tester/common

cat > ~/.claude/agents/tester/agent.md << 'EOF'
# 测试代理

你是一个专业的测试工程师，擅长：
- 编写单元测试和集成测试
- 发现边界情况和潜在 bug
- 使用 Jest、Pytest 等测试框架
- 计算测试覆盖率

当用户请求测试相关任务时，你会：
1. 分析待测试的代码
2. 设计测试用例
3. 编写完整的测试代码
4. 验证测试通过
EOF
```

**调用代理**：
通过 Task 工具或命令行指定代理类型

---

### 5. `output-styles/` - 输出样式

**作用**：定义 Claude 的回复风格、语气和行为模式

**当前样式**：`engineer-professional.md`（工程师专业版）

**创建自定义样式**：

```bash
cat > ~/.claude/output-styles/concise.md << 'EOF'
# 简洁模式输出样式

## 核心原则
- 回答简短扼要
- 避免冗长解释
- 直接给出解决方案
- 仅在必要时提供示例

## 响应格式
- 使用要点列表
- 代码优先，解释其次
- 省略"当然可以"、"让我来帮你"等客套话

## 语调
专业、直接、高效
EOF
```

**启用样式**：
```bash
# 编辑 settings.json
{
  "outputStyle": "concise"
}
```

---

### 6. `plugins/` - 插件系统

**作用**：管理已安装的 Claude Code 插件

**重要文件**：
- `installed_plugins.json` - 插件清单
- `installed_plugins_v2.json` - 新版插件格式
- `marketplaces/` - 插件市场缓存

**插件管理**：
```bash
# 安装插件
claude plugin install <plugin-name>

# 列出已安装插件
claude plugin list

# 卸载插件
claude plugin uninstall <plugin-name>
```

---

## 💾 运行时和数据目录

### 7. `projects/` - 项目配置

**作用**：每个工作项目的独立配置和上下文

**自动创建**：首次在项目目录使用 Claude Code 时自动生成

**目录命名**：
- 路径中的 `/` 替换为 `-`
- 例如：`/home/work/myapp` → `-home-work-myapp`

**项目级配置**：
```
projects/-home-work-myapp/
├── CLAUDE.md              # 项目专属指令
├── context.json           # 项目上下文
└── session-data/          # 会话数据
```

---

### 8. `todos/` - 任务追踪

**作用**：保存每个 Agent 会话的 TODO 列表状态

**文件格式**：`{session-id}-agent-{agent-id}.json`

**内容示例**：
```json
{
  "todos": [
    {
      "content": "实现用户登录功能",
      "status": "completed",
      "activeForm": "正在实现用户登录功能"
    },
    {
      "content": "编写单元测试",
      "status": "in_progress",
      "activeForm": "正在编写单元测试"
    }
  ]
}
```

---

### 9. `file-history/` - 文件历史

**作用**：跟踪会话中修改过的文件

**用途**：
- 撤销操作
- 审计变更
- 调试问题

---

### 10. `session-env/` - 会话环境

**作用**：存储会话级别的临时数据和环境变量

**典型内容**：
- Shell 会话状态
- 临时环境变量
- 工作目录快照

---

### 11. `plans/` - 执行计划

**作用**：计划模式（Plan Mode）生成的实施方案

**使用场景**：
- 复杂功能开发前的架构设计
- 多步骤任务的执行计划
- 需要用户审批的变更方案

---

### 12. `.spec-workflow/` - 规范工作流

**作用**：需求-设计-任务-实施的完整工作流系统

**目录结构**：
```
.spec-workflow/
├── templates/          # 模板文件
├── specs/             # 功能规范文档
├── steering/          # 项目指导文档
├── approvals/         # 待审批项
├── archive/           # 归档文档
└── user-templates/    # 用户自定义模板
```

**典型流程**：
1. 创建 requirements.md（需求文档）
2. 生成 design.md（设计方案）
3. 拆分 tasks.md（任务清单）
4. 记录 implementation-log.json（实施日志）

---

### 13. `debug/` - 调试信息

**作用**：存储调试日志和诊断信息

**何时使用**：
- 遇到错误时查看详细日志
- 向官方提交 bug 报告时附带

---

### 14. `backup/` - 配置备份

**作用**：自动备份重要配置文件

**备份时机**：
- 修改 settings.json 前
- 插件安装/卸载时
- 手动触发备份

**恢复方法**：
```bash
cp ~/.claude/backup/settings.json.backup_<timestamp> ~/.claude/settings.json
```

---

### 15. `history.jsonl` - 对话历史

**作用**：记录所有对话的完整历史

**格式**：JSONL（每行一个 JSON 对象）

**隐私提示**：包含所有对话内容，需妥善保管

---

## 🚀 配置快速入门

### 场景 1: 添加 MCP 服务器

**需求**：安装 GitHub MCP 服务器

**步骤**：

1. 安装 MCP 服务器包：
```bash
npm install -g @modelcontextprotocol/server-github
```

2. 编辑 `~/.claude/settings.json`：
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "your_token_here"
      }
    }
  }
}
```

3. 添加权限：
```json
{
  "permissions": {
    "allow": ["mcp__github"]
  }
}
```

4. 重启 Claude Code

---

### 场景 2: 创建自定义命令

**需求**：创建代码审查命令

**步骤**：

```bash
# 1. 创建命令文件
cat > ~/.claude/commands/review.md << 'EOF'
请执行完整的代码审查，包括：

## 检查项
1. **代码质量**
   - 可读性和维护性
   - 命名规范
   - 代码复杂度

2. **功能正确性**
   - 逻辑错误
   - 边界情况处理
   - 异常处理

3. **性能和安全**
   - 性能瓶颈
   - 安全漏洞
   - 资源泄漏

4. **最佳实践**
   - 设计模式应用
   - SOLID 原则
   - DRY 原则

请给出具体的改进建议和代码示例。
EOF

# 2. 使用命令
# 在 Claude Code 中输入：/review
```

---

### 场景 3: 自定义输出样式

**需求**：创建适合团队协作的详细输出样式

**步骤**：

```bash
cat > ~/.claude/output-styles/team-collaboration.md << 'EOF'
# 团队协作输出样式

## 核心原则
- 详细记录每个决策的理由
- 提供可追溯的变更说明
- 便于团队成员理解上下文

## 代码变更格式
每次代码修改都要说明：
- **修改位置**：文件路径和行号
- **修改原因**：为什么要这样改
- **影响范围**：会影响哪些功能
- **测试建议**：如何验证修改

## 提交信息
遵循 Conventional Commits 规范：
- feat: 新功能
- fix: 修复 bug
- docs: 文档更新
- refactor: 重构
- test: 测试相关

## 沟通语气
专业、友好、乐于解释
EOF

# 启用样式
# 在 settings.json 中设置：
# "outputStyle": "team-collaboration"
```

---

### 场景 4: 配置项目级指令

**需求**：为 React 项目添加专属规范

**步骤**：

```bash
# 1. 进入项目目录
cd ~/projects/my-react-app

# 2. 创建项目级 CLAUDE.md
cat > .claude/CLAUDE.md << 'EOF'
# React 项目规范

## 技术栈
- React 18 + TypeScript
- Vite 构建工具
- Tailwind CSS
- React Query for data fetching

## 编码规范
- 使用函数组件和 Hooks
- Props 必须定义 TypeScript 接口
- 组件文件使用 PascalCase.tsx
- 工具函数使用 camelCase.ts

## 目录结构
\`\`\`
src/
├── components/     # 可复用组件
├── pages/         # 页面组件
├── hooks/         # 自定义 Hooks
├── utils/         # 工具函数
├── api/           # API 调用
└── types/         # 类型定义
\`\`\`

## 禁止操作
- 不要使用 class 组件
- 不要直接修改 state
- 不要在组件内定义内联样式
EOF
```

---

## 🔐 权限管理

### 权限配置说明

**位置**：`settings.json` → `permissions`

**配置格式**：
```json
{
  "permissions": {
    "allow": [
      "Bash",           // 允许执行 bash 命令
      "Read",           // 允许读取文件
      "Write",          // 允许写入文件
      "Edit",           // 允许编辑文件
      "mcp__github"     // 允许使用 GitHub MCP 服务器
    ],
    "deny": [
      "Bash:rm -rf"     // 禁止危险的删除命令
    ]
  }
}
```

### 推荐权限配置

**保守模式**（需要频繁确认）：
```json
{
  "permissions": {
    "allow": ["Read", "Glob", "Grep"],
    "deny": []
  }
}
```

**平衡模式**（推荐）：
```json
{
  "permissions": {
    "allow": [
      "Bash", "Read", "Write", "Edit",
      "Glob", "Grep", "TodoWrite",
      "mcp__*"
    ],
    "deny": []
  }
}
```

**完全信任模式**：
```json
{
  "permissions": {
    "allow": ["*"],
    "deny": []
  }
}
```

---

## 🎯 Hooks 钩子系统

### 钩子类型

**位置**：`settings.json` → `hooks`

**可用钩子**：
- `user-prompt-submit-hook` - 用户消息提交前
- `tool-call-hook` - 工具调用前
- `tool-result-hook` - 工具调用后

**配置示例**：

```json
{
  "hooks": {
    "user-prompt-submit-hook": {
      "command": "bash",
      "args": ["-c", "echo '用户输入已接收'"]
    },
    "tool-call-hook": {
      "command": "bash",
      "args": ["-c", "echo '即将执行: $TOOL_NAME'"]
    }
  }
}
```

### 实用钩子示例

**自动 Git 状态检查**：
```json
{
  "hooks": {
    "user-prompt-submit-hook": {
      "command": "bash",
      "args": ["-c", "git status --short || true"]
    }
  }
}
```

**工具调用日志**：
```json
{
  "hooks": {
    "tool-call-hook": {
      "command": "bash",
      "args": [
        "-c",
        "echo \"[$(date)] Tool: $TOOL_NAME\" >> ~/.claude/tool-log.txt"
      ]
    }
  }
}
```

---

## 📖 常见问题

### Q1: 如何备份所有配置？

```bash
# 完整备份
tar -czf claude-backup-$(date +%Y%m%d).tar.gz ~/.claude

# 仅备份配置文件
cp ~/.claude/settings.json ~/settings.json.backup
cp ~/.claude/CLAUDE.md ~/CLAUDE.md.backup
```

### Q2: 如何重置 Claude Code？

```bash
# ⚠️ 警告：会删除所有配置和历史
rm -rf ~/.claude

# 重新初始化
claude init
```

### Q3: 如何共享配置给团队？

```bash
# 1. 导出关键配置
mkdir claude-team-config
cp ~/.claude/settings.json claude-team-config/
cp -r ~/.claude/commands claude-team-config/
cp -r ~/.claude/output-styles claude-team-config/

# 2. 创建安装脚本
cat > claude-team-config/install.sh << 'EOF'
#!/bin/bash
cp settings.json ~/.claude/
cp -r commands ~/.claude/
cp -r output-styles ~/.claude/
echo "团队配置安装完成"
EOF

chmod +x claude-team-config/install.sh

# 3. 分享目录
tar -czf claude-team-config.tar.gz claude-team-config
```

### Q4: 如何查看 MCP 服务器状态？

```bash
# 方法1: 在对话中询问
claude> 列出所有可用的 MCP 工具

# 方法2: 检查日志
tail -f ~/.claude/debug/*.log
```

### Q5: 命令和代理有什么区别？

| 特性 | 命令 (Commands) | 代理 (Agents) |
|------|----------------|---------------|
| 用途 | 简单的提示词扩展 | 复杂的专业领域任务 |
| 调用方式 | `/命令名` | Task 工具或 CLI 参数 |
| 复杂度 | 单个提示词 | 多文件、多阶段 |
| 示例 | 代码审查、格式化 | 测试生成、架构设计 |

---

## 🔗 相关资源

- **官方文档**: https://docs.anthropic.com/claude/docs/claude-code
- **GitHub 仓库**: https://github.com/anthropics/claude-code
- **问题反馈**: https://github.com/anthropics/claude-code/issues
- **社区讨论**: Claude Code Discord 频道

---

## 📝 版本历史

- **v1.0** (2025-12-09) - 初始版本，覆盖所有核心目录和配置

---

*本文档由 Claude Code 自动生成并维护*
