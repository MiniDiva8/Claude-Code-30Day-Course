# 第一阶段：基础认知

**涵盖天数**：Day 1 - Day 7
**核心主题**：环境搭建、核心交互模式、文件工具、搜索导航、任务管理

---

## Day 1｜Claude 生态概览

### 学习目标

- 理解 Claude 家族的定位差异
- 掌握 Claude Code 的核心能力
- 了解 Claude Code 的应用场景

### 核心内容

#### Claude 家族介绍

| 产品 | 定位 | 使用场景 |
|------|------|----------|
| **Claude** | AI 助手 | 对话、写作、分析 |
| **Claude Code** | 终端编程助手 | 代码生成、重构、调试 |
| **Claude Agent SDK** | 构建自定义 Agent | 开发者集成到自有系统 |

#### Claude Code 本质

Claude Code 是一个 **agentic coding tool**，生活在你的终端中，能够：

- 理解你的代码库
- 执行日常编程任务
- 处理 Git 工作流
- 通过自然语言命令驱动

#### 核心能力矩阵

| 能力 | 工具/方式 | 说明 |
|------|----------|------|
| **文件读写** | Read/Write/Edit | 读取、创建、编辑代码文件 |
| **命令执行** | Bash | 运行终端命令（构建、测试、部署） |
| **代码搜索** | Grep/Glob | 在代码库中查找内容 |
| **Skills** | 斜杠命令 | 调用预置或自定义的工作流 |
| **MCP 扩展** | MCP 服务器 | 连接外部工具（GitHub、Brave Search） |
| **子 Agent** | Agent 工具 | 并行处理复杂任务 |

#### 典型应用场景

1. **自动化代码生成与重构** — 让 Claude 帮你生成或重写代码
2. **代码审查** — 分析代码质量、识别潜在问题
3. **调试与问题诊断** — 定位错误、分析日志
4. **文档生成与整理** — 自动生成或更新文档
5. **Git 工作流** — 提交、推送、创建 PR

### 动手实践

1. **验证安装** — 在终端运行：
   ```bash
   claude --version
   ```
   确认显示 v2.1.163 或更高版本

2. **启动交互式会话** — 运行：
   ```bash
   claude
   ```
   用一句话向 Claude 描述你的项目，例如：
   ```
   这是一个使用 React + TypeScript 构建的电商后台管理系统
   ```

3. **观察 Claude 的响应** — 注意它是否正确理解了项目上下文

### 配套 Skills

本阶段主要熟悉环境，Skills 暂不激活。

### 复盘问题

- Claude Code 和普通的 AI 对话助手有什么本质区别？
- 你认为 Claude Code 最适合解决哪类问题？

---

## Day 2｜安装配置与认证

### 学习目标

- 完成 Claude Code 环境配置
- 理解权限系统的运作方式
- 掌握 API 配置方法

### 核心内容

#### 安装方式一览

| 操作系统 | 推荐安装方式 |
|----------|--------------|
| **macOS/Linux** | `curl -fsSL https://claude.ai/install.sh \| bash` |
| **Windows** | `irm https://claude.ai/install.ps1 \| iex` |
| **Homebrew** | `brew install --cask claude-code` |
| **WinGet** | `winget install Anthropic.ClaudeCode` |

#### 认证流程

```bash
claude auth login
```

这会打开浏览器进行 OAuth 登录。

**注意**：你当前使用的是 MiniMax API 端点（非官方 Anthropic），认证方式可能不同。

#### 你当前环境的 API 配置

```json
{
  "ANTHROPIC_BASE_URL": "https://api.minimaxi.com/anthropic",
  "ANTHROPIC_AUTH_TOKEN": "sk-cp-...",
  "ANTHROPIC_DEFAULT_MODEL": "MiniMax-M2.7"
}
```

#### 权限系统详解

Claude Code 有独立的权限控制，避免误执行危险操作。

**权限模式**：

| 模式 | 说明 |
|------|------|
| `allow` | 明确允许的操作 |
| `deny` | 明确禁止的操作 |
| `ask` | 运行时询问确认 |
| `bypassPermissions` | 绕过所有权限（危险操作） |

**权限规则语法**：

```
Bash(git *)              # 允许所有 git 命令
Bash(npm test)           # 只允许 npm test
Read ~/Desktop/**        # 允许读取桌面及子目录
Edit(.claude)            # 允许编辑 .claude 目录
WebSearch                # 允许联网搜索
```

**配置文件位置**：

| 位置 | 作用域 | 用途 |
|------|--------|------|
| `~/.claude/settings.json` | 全局 | 个人偏好、API 密钥 |
| `.claude/settings.json` | 项目级 | 团队共享配置 |
| `.claude/settings.local.json` | 本地 | 个人覆盖，gitignore |

### 动手实践

1. **查看当前权限配置**：
   ```bash
   cat ~/.claude/settings.json
   ```

2. **添加一个允许的 Bash 命令** — 编辑 `settings.json`：
   ```json
   {
     "permissions": {
       "allow": [
         "Bash(git status)",
         "Bash(npm *)"
       ]
     }
   }
   ```

3. **运行诊断命令**：
   ```bash
   claude doctor
   ```
   检查配置状态是否正常

### 配套 Skills

本阶段主要熟悉环境，Skills 暂不激活。

### 复盘问题

- 权限规则中的通配符 `*` 代表什么？
- 全局配置和项目级配置有什么区别？

---

## Day 3｜核心交互模式

### 学习目标

- 掌握三种基础交互方式
- 理解权限控制机制
- 能够在不同场景下选择正确的交互模式

### 核心内容

#### 三种基础交互模式

##### 1. 直接对话模式

**单次命令执行**：
```bash
claude "帮我重构 auth.py 中的登录逻辑"
```

**交互式会话**：
```bash
claude
# 然后在提示符下输入问题
```

##### 2. 斜杠命令（Skills）

触发预置的工作流：
```
/brainstorming     # 头脑风暴与设计
/code-review      # 代码审查
/verify           # 验证代码行为
/plugin list     # 列出已安装插件
```

**你已有的 Skills**（来自 Claude-Super-Template）：

| Skill | 触发词 | 用途 |
|-------|--------|------|
| brainstorming | /brainstorming | 创意发散与设计 |
| writing-plans | /writing-plans | 设计转实现计划 |
| zh-code-reviewer | 审查代码 | 中文代码审查 |
| security-review | 安全检查 | 安全审查 |
| tdd-workflow | TDD | 测试驱动开发 |

##### 3. API 模式（headless）

无交互式界面，直接处理输入：
```bash
claude -p "解释这段代码" < file.py
claude -p "重构这个函数" --input-file src/utils.ts
```

**常用选项**：
- `-p, --prompt`：指定提示
- `--input-file`：输入文件
- `--output-format`：输出格式（text/json）

#### 权限控制机制

**首次执行危险操作时的确认提示**：
```
Permission required to run: Bash(rm -rf /tmp/test)
Allow this command to run? [y/N]
```

**权限模式设置**：
```json
{
  "permissions": {
    "defaultMode": "ask"  // default/ask/acceptEdits/dontAsk
  }
}
```

**always 模式**：自动批准安全操作
```json
{
  "permissions": {
    "defaultMode": "acceptEdits"
  }
}
```

### 动手实践

1. **直接对话** — 让 Claude 解释一个项目文件：
   ```
   claudem "解释 src/api/user.ts 中的 getUser 函数"
   ```

2. **斜杠命令** — 查看已安装插件：
   ```
   /plugin list
   ```

3. **API 模式** — 处理一个文件并观察输出：
   ```bash
   claude -p "统计这个文件的行数" --input-file src/main.ts
   ```

### 配套 Skills

本阶段主要熟悉交互模式，Skills 暂不激活。

### 复盘问题

- 什么场景适合用直接对话，什么场景适合用斜杠命令？
- API 模式适合在什么场景使用？

---

## Day 4｜文件操作工具

### 学习目标

- 熟练掌握 Read/Write/Edit 三大工具
- 理解各工具的适用场景
- 能够正确处理大文件和特殊文件

### 核心内容

#### Read 工具

**功能**：读取文件内容

**语法**：
```
Read(file_path, limit?, offset?)
```

**参数说明**：

| 参数 | 类型 | 说明 |
|------|------|------|
| `file_path` | string | 文件路径（绝对或相对） |
| `limit` | number? | 限制读取的行数 |
| `offset` | number? | 从第几行开始读取 |

**特殊能力**：
- 支持 PDF 文件读取
- 支持图片读取（会作为多模态输入）
- 单文件 Grep 后可直接 Edit（v2.1.160 修复）

**示例**：
```
Read(src/utils.ts)              # 读取整个文件
Read(src/utils.ts, limit: 50)  # 只读前50行
Read(src/utils.ts, offset: 100, limit: 50)  # 读第100-150行
```

#### Write 工具

**功能**：写入或创建文件（整文件写入，非追加）

**语法**：
```
Write(content, file_path)
```

**特性**：
- 如果文件不存在，创建新文件
- 如果文件存在，覆盖原有内容
- 不是追加模式

**示例**：
```
Write("# Hello World\n", docs/README.md)
```

#### Edit 工具

**功能**：对文件进行精准编辑

**语法**：
```
Edit(file_path, old_string, new_string)
```

**参数说明**：

| 参数 | 类型 | 说明 |
|------|------|------|
| `file_path` | string | 文件路径 |
| `old_string` | string | 要替换的原文（必须唯一可识别） |
| `new_string` | string | 替换后的内容 |

**关键特性**：
- **精确替换**：不是正则表达式，是字面字符串
- **必须唯一**：`old_string` 必须在文件中唯一
- **保留缩进**：确保 old_string 的缩进与原文一致

**批量替换**：
```
Edit(file_path, old_string, new_string, replace_all: true)
```

**示例**：
```
Edit("src/config.ts", "export const API_URL = 'old'", "export const API_URL = 'https://new.com'")
```

### 动手实践

1. **读取大文件的指定范围** — 用 Read 读取一个文件的第 50-100 行

2. **修改配置文件** — 用 Edit 修改项目中的配置项（如 API_URL）

3. **创建新文件** — 用 Write 创建一个新的 Markdown 文件

4. **测试 Edit 唯一性** — 尝试用一个不唯一的 old_string，观察错误

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| build-fix | build fix | 构建错误自动修复 |

### 复盘问题

- Edit 和 Write 的本质区别是什么？
- 为什么 old_string 必须唯一？

---

## Day 5｜搜索与导航工具

### 学习目标

- 掌握 Grep 和 Glob 的高级用法
- 能够组合使用多种搜索工具
- 能够在大规模代码库中快速定位内容

### 核心内容

#### Grep 工具

**功能**：在代码库中搜索正则表达式内容

**语法**：
```
Grep(path?, pattern, output_mode?, glob?, context?)
```

**参数说明**：

| 参数 | 类型 | 说明 |
|------|------|------|
| `path` | string? | 搜索目录，默认为当前目录 |
| `pattern` | string | 正则表达式模式 |
| `output_mode` | string? | content/files_with_matches/count |
| `glob` | string? | 文件过滤器（如 `*.ts`） |
| `context` | number? | 显示匹配前后的行数 |

**输出模式**：

| 模式 | 说明 |
|------|------|
| `content` | 显示匹配行及内容（默认） |
| `files_with_matches` | 只显示文件名 |
| `count` | 显示匹配数量 |

**正则表达式示例**：
```
Grep(pattern: "function\\s+\\w+")           # 搜索函数定义
Grep(pattern: "//\\s*TODO")                  # 搜索 TODO 注释
Grep(pattern: "\\.then\\(")                  # 搜索 Promise 调用
```

**组合 glob 过滤器**：
```
Grep(path: "src/", pattern: "useState", glob: "*.tsx")
```

#### Glob 工具

**功能**：按 glob 模式查找文件路径

**语法**：
```
Glob(pattern, path?)
```

**常用 glob 模式**：

| 模式 | 含义 |
|------|------|
| `**/*.ts` | 所有 TypeScript 文件 |
| `**/*.js` | 所有 JavaScript 文件 |
| `src/**/*` | src 目录下的所有文件 |
| `**/test*.ts` | 以 test 开头的 TypeScript 文件 |
| `**/node_modules/**` | node_modules 目录 |

**特性**：
- 返回结果按修改时间排序
- 尊重 .gitignore 规则

**示例**：
```
Glob("**/*.ts")              # 找所有 TS 文件
Glob("src/**/*.tsx")          # src 下的所有 TSX 文件
Glob("**/*.json")            # 所有 JSON 文件
```

#### 组合使用模式

**典型工作流**：
```
# 先找文件，再搜内容
Glob("**/*.ts") 
  → Grep("useState", path: "src/")

# 搜索 + 上下文
Grep(pattern: "API_URL", output_mode: "content", context: 3)
```

### 动手实践

1. **用 Glob 找出项目中所有 TypeScript 文件**：
   ```
   Glob("**/*.ts")
   ```

2. **用 Grep 搜索特定函数名**：
   ```
   Grep(pattern: "getUser", output_mode: "content")
   ```

3. **统计某个 API 路由出现次数**：
   ```
   Grep(pattern: "/api/users", output_mode: "count")
   ```

4. **组合搜索** — 找 src 目录下所有 tsx 文件中的 useState：
   ```
   Glob("src/**/*.tsx")
   Grep(path: "src/", pattern: "useState", glob: "*.tsx")
   ```

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| perf-profiler | 性能优化 | 性能分析定位瓶颈 |

### 复盘问题

- Grep 的 `content` 模式和 `files_with_matches` 模式的区别是什么？
- 什么场景下需要组合使用 Glob 和 Grep？

---

## Day 6｜任务管理工具

### 学习目标

- 掌握 TaskCreate/TaskUpdate/TaskList 的使用
- 理解任务依赖关系的建立方法
- 能够配合 planning-with-files Skill 使用

### 核心内容

#### 任务工具一览

| 工具 | 功能 |
|------|------|
| `TaskCreate` | 创建新任务 |
| `TaskUpdate` | 更新任务状态、添加依赖 |
| `TaskGet` | 获取任务详情 |
| `TaskList` | 列出所有任务 |

#### 任务状态流转

```
pending → in_progress → completed
         ↓
       deleted
```

#### TaskCreate

**语法**：
```
TaskCreate(subject, description?, activeForm?, metadata?)
```

**参数说明**：

| 参数 | 类型 | 说明 |
|------|------|------|
| `subject` | string | 任务标题（祈使句） |
| `description` | string? | 详细描述 |
| `activeForm` | string? | 进行中的显示文本 |
| `metadata` | object? | 自定义元数据 |

**示例**：
```
TaskCreate(subject: "配置 API 密钥", description: "在 .env.local 中配置 API_KEY", activeForm: "配置 API 密钥")
```

#### TaskUpdate

**语法**：
```
TaskUpdate(taskId, status?, owner?, addBlocks?, addBlockedBy?)
```

**参数说明**：

| 参数 | 类型 | 说明 |
|------|------|------|
| `taskId` | string | 任务 ID |
| `status` | string? | new status |
| `owner` | string? | 任务负责人 |
| `addBlocks` | string[]? | 阻塞此任务的任务 |
| `addBlockedBy` | string[]? | 阻塞此任务的任务 |

**依赖关系示例**：
```
TaskUpdate(taskId: "2", addBlockedBy: ["1"])  # 任务2被任务1阻塞
```

#### planning-with-files Skill

**核心理念**：用持久化 Markdown 文件作为"磁盘上的工作记忆"

**3-File 模式**：

| 文件 | 用途 | 更新时机 |
|------|------|----------|
| `task_plan.md` | 追踪阶段和进度 | 每阶段后 |
| `notes.md` | 存储研究发现 | 研究过程中 |
| `[deliverable].md` | 最终输出 | 完成时 |

**task_plan.md 模板**：
```markdown
# Task Plan: <简要描述>

## Goal
一句话描述最终状态

## Phases
- [ ] Phase 1: 计划和设置
- [ ] Phase 2: 研究/收集信息
- [ ] Phase 3: 执行/构建
- [ ] Phase 4: 审查和交付

## Key Questions
1. 要回答的问题

## Decisions Made
- [决策]: [理由]

## Errors Encountered
- [错误]: [解决方案]

## Status
**Currently in Phase X** - 当前做什么
```

### 动手实践

1. **创建3个关联任务**：
   ```
   TaskCreate(subject: "创建项目结构")
   TaskCreate(subject: "配置 TypeScript")
   TaskCreate(subject: "编写构建脚本")
   ```

2. **设置依赖关系** — 任务2和任务3被任务1阻塞

3. **用 TaskList 查看任务列表**

4. **创建 planning-with-files 格式的 task_plan.md**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| planning-with-files | /plan | 文件式规划 |

### 复盘问题

- 什么时候适合用 Task 工具，什么时候适合用 planning-with-files？
- 如何在 planning-with-files 中体现任务依赖关系？

---

## Day 7｜阶段实战：完整项目分析

### 学习目标

整合前 6 天知识，完成一个真实项目分析

### 实战任务

1. **技术栈梳理**
   - 用 Glob 找出项目中的配置文件（package.json, tsconfig.json 等）
   - 用 Grep 搜索关键依赖或导入语句

2. **架构理解**
   - 用 Read 阅读核心文件
   - 理解项目的目录结构

3. **创建分析任务**
   - 用 TaskCreate 创建代码审查任务
   - 设置合理的依赖顺序

4. **输出分析报告**
   - 将分析结果写入 `task_plan.md`
   - 记录发现的关键信息和疑问

### 实战模板

```markdown
# 项目分析报告：<项目名称>

## 技术栈
- 框架：
- 语言：
- 构建工具：
- 主要依赖：

## 项目结构
```
<目录结构>
```

## 核心文件
| 文件 | 用途 |
|------|------|
| src/main.ts | 入口文件 |
| src/App.tsx | 主组件 |

## 关键发现
1. ...
2. ...

## 待深入研究
- [ ] 认证流程
- [ ] 数据流
```

### 阶段复盘问题

- 哪些工具配合使用最有效率？
- 权限配置是否需要调整？
- 发现了哪些 Skills 可以辅助后续工作？

---

## 阶段一总结

### 学习成果检查清单

| 天数 | 技能 | 掌握程度 |
|------|------|----------|
| Day 1 | 生态概览 | □ 理解 □ 掌握 □ 熟练 |
| Day 2 | 安装配置 | □ 理解 □ 掌握 □ 熟练 |
| Day 3 | 交互模式 | □ 理解 □ 掌握 □ 熟练 |
| Day 4 | 文件操作 | □ 理解 □ 掌握 □ 熟练 |
| Day 5 | 搜索导航 | □ 理解 □ 掌握 □ 熟练 |
| Day 6 | 任务管理 | □ 理解 □ 掌握 □ 熟练 |
| Day 7 | 项目分析 | □ 理解 □ 掌握 □ 熟练 |

### 进入第二阶段前准备

确保你已经：
- [ ] 安装并配置好 Claude Code
- [ ] 理解三种交互模式的使用场景
- [ ] 熟练掌握 Read/Write/Edit/Grep/Glob 工具
- [ ] 能够使用 Task 工具管理任务
- [ ] 完成 Day 7 的实战任务

### 下一步

进入第二阶段：[PART-02.md](./PART-02.md)
核心工作流：设计 → 规划 → 执行 → 审查 → 完成