# 附录

---

## A. Skills 触发词速查表

### Superpowers 核心工作流

| Skill | 触发词 | 用途 |
|-------|--------|------|
| brainstorming | `/brainstorming` | 创意发散与设计 |
| writing-plans | `/writing-plans` | 设计转实现计划 |
| executing-plans | `/executing-plans` | 执行实现计划 |
| subagent-driven-development | `/subagent` | 子 Agent 驱动开发 |
| finishing-a-development-branch | `/finish` | 分支完成与合并 |

### 质量保障 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| zh-code-reviewer | `审查代码` / `code review` | 中文代码审查 |
| security-review | `安全检查` / `security audit` | 安全审查 |
| tdd-workflow | `TDD` / `测试驱动开发` | 测试驱动开发 |
| build-fix | `build fix` / `编译报错` | 构建错误自动修复 |
| perf-profiler | `性能优化` / `分析性能` | 性能分析 |
| frontend-design | `/frontend` | 前端界面设计 |
| refactor-advisor | `/refactor` | 重构建议 |

### 测试相关 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| api-tester | `/api-test` | API 测试 |
| webapp-testing | `/test-web` | Web 应用测试 |
| e2e-test-generator | `/e2e` | E2E 测试生成 |
| local-diff-review | `/diff` | 本地 Diff 审查 |
| pre-commit-review | `/pre-commit` | 预提交审查 |

### 规划与协作 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| planning-with-files | `/plan` | 文件式规划 |
| requesting-code-review | `/code-review` | 请求代码审查 |

### 内置斜杠命令

| 命令 | 用途 |
|------|------|
| `/plugin list` | 列出已安装插件 |
| `/plugin` | 插件管理 |
| `/bug` | 报告问题 |
| `/btw` | 顺便说（带复制功能） |
| `/mcp` | MCP 服务器管理 |
| `/ide` | IDE 设置 |
| `/effort` | 设置努力级别 |
| `/model` | 选择模型 |
| `/usage-credits` | 使用额度 |

---

## B. 重要版本里程碑

| 版本 | 日期 | 重大功能 |
|------|------|----------|
| **v2.1.163** | 2026-06-04 | `/plugin list`、`\$` 转义、Hook 反馈机制 |
| **v2.1.162** | — | `claude agents --json` 新增 `waitingFor`、并行工具调用 |
| **v2.1.160** | — | 写入保护、`acceptEdits` 保护构建工具 |
| **v2.1.158** | — | Bedrock/Vertex/Foundry 支持 Auto Mode |
| **v2.1.157** | — | 插件自动加载、`claude plugin init` |
| **v2.1.154** | — | Dynamic Workflows（`/ultracode`）、Opus 4.8、Fast Mode |
| **v2.1.153** | — | 完整屏幕模式改进 |
| **v2.1.150** | — | 技能目录自动加载 |
| **v2.1.146** | — | `forceLoginOrgUUID`/`forceLoginMethod` 策略 |
| **v2.1.140** | — | 工作树隔离改进 |

### 版本号语义

```
v2.1.163
 │ │ │
 │ │ └── 补丁版本（Bug 修复）
 │ └──── 功能版本（新功能）
 └────── 主版本（重大变化）
```

### 如何查看当前版本

```bash
claude --version
```

---

## C. 官方内置插件速查

| 插件 | 命令/Skill | 功能 |
|------|------------|------|
| **agent-sdk-dev** | `/new-sdk-app` | Agent SDK 开发工具包 |
| **code-review** | `/code-review` | 多 agent 并行 PR 审查 |
| **commit-commands** | `/commit`、`/commit-push-pr` | Git 工作流自动化 |
| **feature-dev** | `/feature-dev` | 7 阶段功能开发工作流 |
| **frontend-design** | Skill: frontend-design | 前端界面设计 |
| **hookify** | `/hookify`、`/hookify:list` | 自定义 Hooks |
| **plugin-dev** | `/plugin-dev:create-plugin` | 插件开发工具包 |
| **pr-review-toolkit** | `/pr-review-toolkit:review-pr` | PR 审查工具包 |
| **ralph-wiggum** | `/ralph-loop`、`/cancel-ralph` | 自主迭代开发 |
| **security-guidance** | PreToolUse hook | 安全提醒 |

---

## D. 权限规则语法

### 基本语法

| 语法 | 含义 |
|------|------|
| `Bash(npm *)` | 所有以 npm 开头的命令 |
| `Bash(git status)` | 只有 git status |
| `Read ~/Desktop/**` | 桌面及子目录的读取 |
| `Edit(.claude)` | .claude 目录的编辑 |
| `WebSearch` | 所有搜索操作 |

### 通配符

| 通配符 | 含义 | 示例 |
|--------|------|------|
| `*` | 任意字符 | `Bash(npm *)` |
| `**` | 任意路径 | `Read ~/Desktop/**` |
| `?` | 单个字符 | `Read(file?.txt)` |

### 权限模式

| 模式 | 说明 |
|------|------|
| `allow` | 明确允许 |
| `deny` | 明确拒绝 |
| `ask` | 运行时询问 |
| `defaultMode` | 默认行为 |

---

## E. 环境变量参考

| 变量 | 说明 |
|------|------|
| `ANTHROPIC_API_KEY` | API 密钥 |
| `ANTHROPIC_BASE_URL` | API 端点 |
| `ANTHROPIC_MODEL` | 默认模型 |
| `CLAUDE_CODE_SESSION_ID` | 会话 ID |
| `CLAUDE_CODE_TMPDIR` | 临时目录 |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | 启用自动模式 |
| `OTEL_LOG_TOOL_DETAILS` | 遥测工具详情 |

---

## F. Claude Code 目录结构

```
~/.claude/
├── settings.json           # 全局设置
├── skills/               # 全局 Skills
├── plans/                # 计划文件目录
├── memory/              # 记忆系统
└── hooks/                # Hook 配置

项目目录/.claude/
├── settings.json         # 项目级设置
├── settings.local.json  # 本地覆盖（gitignore）
├── skills/              # 项目 Skills
└── hooks/               # 项目 Hooks
```

---

## G. GitHub CLI 常用命令

| 命令 | 用途 |
|------|------|
| `gh auth login` | 登录 GitHub |
| `gh auth status` | 查看登录状态 |
| `gh api <endpoint>` | 调用 GitHub API |
| `gh repo view` | 查看仓库信息 |
| `gh release list` | 列出 releases |
| `gh release view` | 查看 release 详情 |
| `gh issue list` | 列出 issues |

### API 调用示例

```bash
# 获取最新 release
gh api repos/anthropics/claude-code/releases/latest --jq '.tag_name'

# 获取仓库描述
gh api repos/anthropics/claude-code --jq '.description'

# 搜索仓库
gh api search/repos --sort stars --q "claude-code skills"

# 获取文件内容
gh api repos/anthropics/claude-code/contents/README.md --jq '.content' | base64 -d
```

---

## H. 常见问题排查

| 问题 | 解决方案 |
|------|----------|
| `claude: command not found` | 重新安装或检查 PATH |
| `ANTHROPIC_API_KEY required` | 设置 API 密钥环境变量 |
| 权限被拒绝 | 检查 settings.json 配置 |
| MCP 服务器连接失败 | 检查服务器是否运行 |
| 内存不足 | 减少上下文压缩频率 |
| 模型不响应 | 切换模型或检查 API 状态 |

### 诊断命令

```bash
claude doctor          # 运行诊断
claude --version      # 查看版本
claude auth status    # 检查认证
claude mcp list       # 列出 MCP 服务器
```

---

## I. 相关资源链接

### 官方资源

| 资源 | 链接 |
|------|------|
| Claude Code GitHub | https://github.com/anthropics/claude-code |
| 官方文档 | https://code.claude.com/docs |
| Discord 社区 | https://anthropic.com/discord |
| Anthropic 官网 | https://www.anthropic.com |

### 社区资源

| 资源 | 说明 |
|------|------|
| Superpowers | https://github.com/obra/superpowers |
| Claude-Super-Template | 你本地的模板 |

### 更新追踪

| 方式 | 说明 |
|------|------|
| GitHub Releases | https://github.com/anthropics/claude-code/releases |
| CHANGELOG | 仓库中的 CHANGELOG.md |
| `claude update` | 检查更新 |

---

*附录编写完成日期：2026-06-05*
*基于版本：v2.1.163 (2026-06-04)*