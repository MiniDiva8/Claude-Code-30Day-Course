# 第四阶段：高级技能与团队协作

**涵盖天数**：Day 22 - Day 28
**核心主题**：复杂项目规划 → 子 Agent 并行开发 → API/E2E 测试 → 预提交审查 → MCP 扩展 → 自定义 Skill 编写

---

## 本阶段核心理念

从"会用工具"到"定制工作流"。

本阶段聚焦：
- 如何用文件和记忆系统管理复杂项目
- 如何并行处理多个子任务
- 如何确保质量（API 测试、E2E 测试、预提交审查）
- 如何扩展 Claude Code 的能力（MCP、自定义 Skills）

---

## Day 22｜复杂项目规划

### 学习目标

- 深入掌握 planning-with-files Skill
- 理解 3-File 模式的最佳实践
- 能够规划跨阶段的大型项目

### 核心内容

#### planning-with-files 核心理念

> **用持久化 Markdown 文件作为"磁盘上的工作记忆"**

当项目复杂、跨多天、多阶段时，上下文窗口会不足。解决方案：
- 大输出写入文件，不塞 context
- 用文件追踪状态，不用脑子记
- 每个阶段后更新，不用回头找

#### 3-File 模式

| 文件 | 用途 | 更新时机 |
|------|------|----------|
| `task_plan.md` | 追踪阶段和进度 | 每阶段后 |
| `notes.md` | 存储研究发现 | 研究过程中 |
| `[deliverable].md` | 最终输出 | 完成时 |

#### task_plan.md 完整模板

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
1. [Question to answer]

## Decisions Made
- [Decision]: [Rationale]

## Errors Encountered
- [Error]: [Resolution]

## Status
**Currently in Phase X** - [What I'm doing now]
```

#### 关键规则

| 规则 | 说明 |
|------|------|
| **ALWAYS Create Plan First** | 从不开始复杂任务而不创建 `task_plan.md` |
| **Read Before Decide** | 做重大决定前先读计划文件 |
| **Update After Act** | 完成阶段后立即更新 |
| **Store, Don't Stuff** | 大输出写入文件，不塞 context |
| **Log All Errors** | 每个错误都记录解决方案 |

#### 使用场景判断

**适合使用**：
- 3+ 步骤的多步骤任务
- 研究任务（收集信息、分析）
- 建造/创造某物
- 跨多个工具调用的任务

**不适合使用**：
- 简单问题
- 单文件编辑
- 快速查找
- 即时问答

### 动手实践

1. **规划一个跨 3 个阶段的小项目**（如"重构用户模块"）

2. **创建 3 个文件的初始版本**：
   - `task_plan.md`
   - `notes.md`
   - `research.md`（作为 deliverable）

3. **完成每个阶段后更新 `task_plan.md`** — 标记进度

4. **观察 context 如何保持清晰**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| planning-with-files | /plan | 文件式规划 |

### 复盘问题

- planning-with-files 和简单的 Task 工具有什么区别？
- 什么情况下应该把信息存入文件而不是留在 context？

---

## Day 23｜子 Agent 并行开发

### 学习目标

- 深入掌握 subagent-driven-development
- 理解模型选择对效率的影响
- 能够在大项目中并行处理多任务

### 核心内容

#### subagent-driven-development 完整流程

```
Loop: Per Task
1. 分配 implementer subagent（完整任务文本+上下文）
2. 回答问题（如 implementer 有疑问）
3. Implementer 实现、测试、提交、自审
4. 分配 spec compliance reviewer
5. 如有问题 → implementer 修复 → 重新审查
6. 分配 code quality reviewer
7. 如有问题 → implementer 修复 → 重新审查
8. 标记任务完成

After All Tasks:
- 分配最终代码审查者
- 使用 finishing-a-development-branch
```

#### 模型选择优化

| 任务 | 模型 | 原因 |
|------|------|------|
| 独立函数实现 | **Haiku** | 快速、便宜、足够 |
| 数据转换逻辑 | **Sonnet** | 标准和能力 |
| 多文件协调 | **Sonnet** | 需要更多上下文 |
| 架构设计 | **Opus** | 最强推理 |
| 代码审查 | **Opus** | 专业判断 |

#### 并行 vs 串行

**并行适用场景**：
- 多个独立任务
- 无相互依赖
- 需要加速整体进度

**串行适用场景**：
- 任务有依赖关系
- 需要前一个结果
- 资源有限

#### 处理 Implementer 状态

| 状态 | 处理方式 |
|------|----------|
| `DONE` | 继续到 spec compliance review |
| `DONE_WITH_CONCERNS` | 判断是否影响正确性/范围 |
| `NEEDS_CONTEXT` | 提供缺失上下文，重新分配 |
| `BLOCKED` | 评估并升级，不强制重试 |

### 动手实践

1. **将一个大任务分解为 4 个子任务**

2. **用 subagent-driven-development 逐个执行**

3. **观察两阶段审查如何提升质量**

4. **对比串行和并行的效率差异**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| subagent-driven-development | /subagent | 子 Agent 驱动开发 |

### 复盘问题

- 什么时候应该并行，什么时候应该串行？
- 两阶段审查的价值在哪里？

---

## Day 24｜API 测试技能

### 学习目标

- 掌握 api-tester Skill
- 理解 API 测试的关键点
- 能够编写完整的 API 测试套件

### 核心内容

#### API 测试要点

| 要点 | 说明 |
|------|------|
| **请求/响应格式** | 验证 JSON 结构 |
| **状态码** | 200=成功，400=客户端错误，500=服务端错误 |
| **错误处理** | 错误响应的格式和消息 |
| **边界条件** | 空值、超长、特殊字符 |
| **认证和授权** | 需要 token 的端点 |

#### 测试用例结构

```typescript
describe('GET /api/users/:id', () => {
  it('返回用户信息成功', async () => {
    const response = await fetch('/api/users/1')
    expect(response.status).toBe(200)
    const data = await response.json()
    expect(data).toHaveProperty('id')
    expect(data).toHaveProperty('name')
  })

  it('处理不存在的用户ID', async () => {
    const response = await fetch('/api/users/999')
    expect(response.status).toBe(404)
  })

  it('验证查询参数格式', async () => {
    const response = await fetch('/api/users?page=-1')
    expect(response.status).toBe(400)
  })

  it('处理无权限访问', async () => {
    const response = await fetch('/api/users/1', {
      headers: { 'Authorization': '' }
    })
    expect(response.status).toBe(401)
  })
})
```

#### 认证测试

```typescript
describe('POST /api/auth/login', () => {
  it('成功登录返回 token', async () => {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ email: 'test@example.com', password: 'password' })
    })
    expect(response.status).toBe(200)
    const data = await response.json()
    expect(data).toHaveProperty('token')
  })

  it('密码错误返回 401', async () => {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      body: JSON.stringify({ email: 'test@example.com', password: 'wrong' })
    })
    expect(response.status).toBe(401)
  })
})
```

### 动手实践

1. **选择一个 REST API 端点**

2. **编写 4 个测试用例**：
   - 正常成功
   - 参数错误
   - 认证失败
   - 边界情况

3. **运行测试验证行为**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| api-tester | /api-test | API测试 |

### 复盘问题

- API 测试和单元测试有什么区别？
- 什么情况下需要模拟认证？

---

## Day 25｜E2E 测试生成

### 学习目标

- 掌握 e2e-test-generator Skill
- 理解 Playwright E2E 测试结构
- 能够编写完整的用户流程 E2E 测试

### 核心内容

#### Playwright E2E 测试结构

```typescript
import { test, expect } from '@playwright/test'

test('用户可以完成登录流程', async ({ page }) => {
  // 1. 导航到页面
  await page.goto('/login')

  // 2. 填写表单
  await page.fill('#email', 'test@example.com')
  await page.fill('#password', 'password123')

  // 3. 提交
  await page.click('#submit')

  // 4. 验证结果
  await expect(page.locator('.success-message')).toBeVisible()
  await expect(page).toHaveURL('/dashboard')
})
```

#### 选择器优先级

| 优先级 | 选择器 | 示例 |
|--------|--------|------|
| **最高** | `role=` | `role('button', { name: 'Submit' })` |
| 其次 | `data-testid=` | `data-testid='submit-btn'` |
| 其次 | `locator()` | `page.locator('.class')` |
| **最低** | XPath | `page.locator('xpath=//button')` |

#### 关键原则

| 原则 | 说明 |
|------|------|
| **Test user-visible behavior** | 测试用户可见行为，不测实现细节 |
| **Semantic selectors** | 使用语义选择器（role、data-testid） |
| **Test isolation** | 每个测试独立设置数据 |
| **Edge cases** | 测试 null、undefined、empty、large 值 |
| **Error paths** | 测试错误路径，不只是 happy path |

#### 常用 Playwright API

```typescript
// 导航
await page.goto(url)
await page.goBack()

// 交互
await page.click(selector)
await page.fill(selector, text)
await page.press(selector, key)

// 断言
await expect(locator).toBeVisible()
await expect(locator).toHaveText(text)
await expect(page).toHaveURL(url)

// 截图
await page.screenshot()
```

### 动手实践

1. **安装 Playwright**（如果没有）：
   ```bash
   npm install -D @playwright/test
   npx playwright install
   ```

2. **编写一个登录流程的 E2E 测试**

3. **运行测试验证流程**：
   ```bash
   npx playwright test
   ```

4. **添加失败场景的测试用例**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| e2e-test-generator | /e2e | E2E测试生成 |

### 复盘问题

- E2E 测试和 API 测试哪个更接近用户？
- 什么情况下应该优先写 E2E 测试？

---

## Day 26｜预提交审查

### 学习目标

- 掌握 pre-commit-review Skill
- 理解 Git hooks 集成方式
- 能够配置自动化的预提交审查

### 核心内容

#### Pre-commit Hook 工作流

```
1. 开发者执行 git commit
2. Pre-commit hook 触发
3. 审查代码质量、一致性、风格
4. 提供修改建议
5. 批准或拒绝提交
```

#### Git Hooks 位置

```
.git/hooks/
  pre-commit          # 提交前
  post-commit        # 提交后
  pre-push           # 推送前
```

#### 预提交审查内容

| 方面 | 检查内容 |
|------|----------|
| **代码风格** | ESLint/Prettier 一致性 |
| **调试代码** | 无 console.log、debugger 残留 |
| **测试覆盖** | 新代码有对应测试 |
| **提交信息** | 符合规范（Conventional Commits） |
| **Secrets** | 无硬编码密钥 |

#### 配置文件示例

**.husky/pre-commit**：
```bash
#!/bin/bash
npx lint-staged
npm test
```

**lint-staged 配置**：
```json
{
  "*.{ts,tsx}": ["eslint --fix", "prettier --write"]
}
```

### 动手实践

1. **配置一个 pre-commit hook**

2. **做一个包含 console.log 的变更**

3. **尝试提交，观察 pre-commit-review 的反馈**

4. **修复问题后重新提交**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| pre-commit-review | /pre-commit | 预提交审查 |

### 复盘问题

- Pre-commit 审查和 post-commit 审查有什么区别？
- 什么检查适合在 pre-commit 进行，什么不适合？

---

## Day 27｜MCP 扩展与集成

### 学习目标

- 理解 MCP（Model Context Protocol）
- 能够配置 MCP 服务器
- 了解常用的 MCP 服务器

### 核心内容

#### MCP 简介

MCP 是一种扩展 Claude Code 能力的协议，允许连接外部工具和服务。

#### MCP 服务器配置

**在 `settings.json` 中配置**：
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-brave-search"]
    }
  }
}
```

#### 常用 MCP 服务器

| 服务器 | 功能 | 用途 |
|--------|------|------|
| **github** | GitHub API 操作 | Issues、PRs、repos |
| **brave-search** | 联网搜索 | 查找解决方案 |
| **filesystem** | 文件系统操作 | 增强文件操作 |
| **sqlite** | SQLite 数据库 | 数据库查询 |

#### MCP 权限控制

| 配置 | 说明 |
|------|------|
| `enableAllProjectMcpServers` | 自动批准所有项目 MCP |
| `enabledMcpjsonServers` | 批准列表 |
| `disabledMcpjsonServers` | 拒绝列表 |

#### 你当前环境的 MCP

你当前配置中未启用标准 MCP 服务，可以根据需要添加。

### 动手实践

1. **查看你当前配置的 MCP 服务器**：
   ```
   /mcp list
   ```

2. **添加一个 MCP 服务器**（如 GitHub MCP）

3. **验证连接和功能**

### 配套 Skills

本节主要理解 MCP 概念，无特定配套 Skill。

### 复盘问题

- MCP 和内置工具的区别是什么？
- 什么场景下需要 MCP？

---

## Day 28｜自定义 Skill 编写

### 学习目标

- 理解 Skill 文件结构
- 掌握 SKILL.md 格式
- 能够创建自己的自定义 Skill

### 核心内容

#### Skill 文件结构

```
.claude/skills/<skill-name>/SKILL.md
```

**可选子目录**：
```
.claude/skills/<skill-name>/
  SKILL.md           # 必需：Skill 定义
  agents/           # 可选：自定义 agents
  commands/          # 可选：自定义命令
  hooks/             # 可选：自定义 hooks
```

#### SKILL.md 格式

```markdown
---
name: <skill-name>
description: 触发条件和用途描述
---

# Skill 名称

## 触发条件
什么时候激活这个 skill

## 工作流程
1. 步骤一
2. 步骤二

## 关键原则
- 原则一
- 原则二

## 输出格式
如何格式化输出
```

#### 前置定义（Frontmatter）

```yaml
---
name: my-custom-skill
description: 当用户要求 <描述> 时激活
---
```

#### 关键部分

| 部分 | 说明 |
|------|------|
| **name** | Skill 名称，用于触发 |
| **description** | 描述触发条件，Claude 用它决定何时激活 |
| **工作流程** | Skill 的主要步骤 |
| **关键原则** | 行为准则 |
| **输出格式** | 如何格式化结果 |

#### writing-skills Skill

Superpowers 中的 `writing-skills` 提供了创建和测试新 Skill 的完整指南。

### 动手实践

1. **创建一个简单的自定义 Skill**（如"代码翻译"Skill）

2. **在项目中测试触发**：
   ```
   /my-custom-skill
   ```

3. **迭代改进直到满意**

4. **将 Skill 移到全局目录**（`~/.claude/skills/`）

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| writing-skills | — | 创建新 Skills 指南（来自 Superpowers） |

### 复盘问题

- Skill 的 description 为什么很重要？
- 什么情况下应该创建自定义 Skill？

---

## 阶段四总结

### 高级技能检查清单

| 技能 | Skill | 掌握程度 |
|------|-------|----------|
| 复杂项目规划 | planning-with-files | □ 熟练 |
| 并行开发 | subagent-driven-development | □ 熟练 |
| API 测试 | api-tester | □ 熟练 |
| E2E 测试 | e2e-test-generator | □ 熟练 |
| 预提交审查 | pre-commit-review | □ 熟练 |
| MCP 扩展 | — | □ 理解 |
| 自定义 Skill | writing-skills | □ 熟练 |

### 下一步

进入第五阶段：[PART-05.md](./PART-05.md)
总结与个性化：知识梳理、CLAUDE.md 编写、长期学习路径