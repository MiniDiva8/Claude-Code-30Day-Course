# 第二阶段：核心工作流技能

**涵盖天数**：Day 8 - Day 14
**核心主题**：头脑风暴与设计 → 计划编写 → 执行与子 Agent → 代码审查 → 分支完成

> 本阶段完整走一遍 **Superpowers** 核心工作流

---

## 本阶段核心理念

Superpowers 工作流强调：**先设计后实现，不跳跃进代码**。

完整工作流：
```
brainstorming → writing-plans → subagent-driven-development 
              → requesting-code-review → finishing-a-development-branch
```

每个 Skill 都是强制执行的工作流，不是建议。

---

## Day 8｜头脑风暴与需求挖掘

### 学习目标

- 理解 brainstorming Skill 的核心理念
- 掌握"一次一问"的 Socratic 提问方式
- 能够通过提问厘清需求和约束

### 核心内容

#### brainstorming 触发方式

```
/brainstorming
```

或者当你准备写任何代码时，Claude Code 会自动触发。

#### 工作流程（8步）

1. **探索项目上下文** — 检查文件、文档、最近提交
2. **评估范围** — 如果请求涉及多个独立子系统，标记并建议拆分
3. **逐个提问** — 一次问一个问题，理解目的/约束/成功标准
4. **偏好多选** — 优先提供选项而不是开放性问题
5. **探索方案** — 提出 2-3 个方案并给出权衡建议
6. **分段展示设计** — 获得用户批准后再继续下一段
7. **写设计文档** — 保存到 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`
8. **Spec 自检** — 检查占位符、矛盾、歧义、范围

#### 关键原则

| 原则 | 说明 |
|------|------|
| **One question at a time** | 一次一问，不堆积问题 |
| **Multiple choice preferred** | 多选优于开放，节省时间 |
| **YAGNI ruthlessly** | You Aren't Gonna Need It，移除不必要功能 |
| **Explore alternatives** | 始终提出 2-3 个方案 |
| **Incremental validation** | 分段展示，获得批准再继续 |
| **Be flexible** | 不理解时返回重新澄清 |

#### 提问策略

**用于理解目的**：
- "你要解决的核心问题是什么？"
- "这个问题现在是怎么处理的？"
- "成功标准是什么？"
- "谁来使用这个功能？"

**用于理解约束**：
- "有什么技术限制吗？"
- "需要兼容哪些现有系统？"
- "性能要求是什么？"

**用于探索方案**：
- 方案 A（简单但有限）：...
- 方案 B（中等复杂度）：...
- 方案 C（复杂但灵活）：...
- **推荐：方案 B**

### 动手实践

1. **激活 brainstorming** — 输入 `/brainstorming`

2. **提出一个你想实现的小功能**（如"添加用户头像上传功能"）

3. **体验"一次一问"的设计流程** — 回答每个问题，观察 Claude 如何逐步厘清需求

4. **观察多选项方案** — 看 Claude 如何提出方案并给出建议

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| brainstorming | /brainstorming | 创意发散与设计 |

### 复盘问题

- brainstorming 和直接让 Claude 实现代码有什么区别？
- 什么情况下应该先做设计，什么情况下可以直接实现？

---

## Day 9｜设计方案制定

### 学习目标

- 理解设计文档的结构和用途
- 掌握分段展示设计的方法
- 能够写出高质量的设计文档

### 核心内容

#### 设计文档位置

```
docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md
```

#### 设计文档结构

```markdown
# 设计文档：<功能名称>

## 目标
一句话描述我们要构建什么，解决什么问题。

## 背景
为什么需要这个功能？现有的问题是什么？

## 方案选项

### 选项 A：<名称>
**优点**：
- ...

**缺点**：
- ...

**适用场景**：...

### 选项 B：<名称>
**优点**：
- ...

**缺点**：
- ...

**适用场景**：...

### 推荐方案：选项 B
理由：...

## 架构设计

### 数据流
<描述数据如何流动>

### 组件关系
<描述组件之间的关系>

### 边界情况处理
<描述异常情况和错误处理>

## 验收标准
1. ...
2. ...
3. ...
```

#### 分段展示与批准

**展示策略**：
- 按复杂度分段
- 每段获得批准后再展示下一段
- 问"这个方向看起来对吗？"

**典型分段顺序**：
1. 目标和背景
2. 方案选择
3. 数据结构
4. 组件设计
5. 验收标准

#### Spec 自检清单

在完成设计文档后，自问：

1. **占位符检查**：是否有 "TBD"、"TODO"、未完成部分？
2. **一致性检查**：各部分是否有矛盾？
3. **范围检查**：是否聚焦在一个可实现的范围内？
4. **歧义检查**：是否有可以有多种解释的描述？

### 动手实践

1. **完成一个功能设计** — 用 brainstorming 完整走完 Day 8 的流程

2. **将设计写入文档** — 保存到指定路径

3. **做 Spec 自检** — 检查并修复发现的问题

4. **请求用户批准** — 将设计文档交给用户审查

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| brainstorming | /brainstorming | 创意发散与设计 |
| writing-plans | /writing-plans | 设计转实现计划 |

### 复盘问题

- 设计文档最重要的部分是哪个？
- 什么情况下需要重新审视设计？

---

## Day 10｜实现计划编写

### 学习目标

- 掌握 writing-plans Skill
- 能够将设计文档分解为小任务
- 理解任务粒度的把握方法

### 核心内容

#### writing-plans 触发方式

```
/writing-plans
```

在 brainstorming 完成后自动触发，或手动调用。

#### 工作流程（4步）

1. **读取设计文档** — 从 `docs/superpowers/specs/` 加载
2. **分解为任务** — 将设计拆分为小任务
3. **编写计划** — 保存到 `docs/superpowers/plans/<feature-name>-plan.md`
4. **获得批准** — 将计划交给用户审查

#### 任务分解原则

**粒度标准**：
- 每个任务 2-5 分钟可完成
- 每个任务独立可验证
- 任务之间有明确的依赖顺序

**任务模板**：
```markdown
### Task N: <任务名称>
**Goal:** 完成什么

**Files:**
- 创建/修改的文件

**Steps:**
1. 具体步骤
2. 具体步骤

**Verification:**
- 如何验证任务完成
```

#### 依赖顺序

被依赖的任务先做：
```
Task 1: 创建数据模型（无依赖）
Task 2: 实现 API 端点（依赖 Task 1）
Task 3: 前端调用 API（依赖 Task 2）
```

#### 计划文档结构

```markdown
# Implementation Plan: <功能名称>

## Overview
<简要描述我们要构建什么>

## Prerequisites
- 任何开始前需要的准备

## Tasks

### Task 1: <任务名称>
...

### Task 2: <任务名称>
...
```

### 动手实践

1. **读取昨天的设计文档**

2. **分解为 4-6 个任务** — 确保每个任务：
   - 有明确的文件和步骤
   - 可以独立验证
   - 有正确的依赖顺序

3. **保存计划** — 写入 `docs/superpowers/plans/`

4. **展示给用户** — 获得批准后再执行

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| writing-plans | /writing-plans | 设计转实现计划 |
| subagent-driven-development | /subagent | 子 Agent 驱动开发 |

### 复盘问题

- 任务粒度太大会有什么风险？
- 任务粒度太小会怎样？

---

## Day 11｜计划执行与子 Agent

### 学习目标

- 掌握 executing-plans Skill
- 理解 subagent-driven-development 的两阶段审查
- 能够在实际项目中执行计划

### 核心内容

#### executing-plans 流程

```
1. 加载并审查计划
2. 逐任务执行，标记进度
3. 按指定验证步骤检验
4. 完成后使用 finishing-a-development-branch
```

**何时使用**：
- 计划已批准，需要在独立会话中执行
- 有明确的实现计划，但任务较多

#### subagent-driven-development 流程

```
Per Task Loop:
1. 分配 implementer subagent（完整任务文本+上下文）
2. 回答 implementer 的问题（如有）
3. Implementer 实现、测试、提交、自审
4. 分配 spec compliance reviewer — 确认代码符合规范
5. 如有问题 → implementer 修复 → 重新审查
6. 分配 code quality reviewer — 检查代码质量
7. 如有问题 → implementer 修复 → 重新审查
8. 标记任务完成

All Tasks 完成后:
- 分配最终代码审查者
- 使用 finishing-a-development-branch
```

**核心理念**：
- 每个任务分配 fresh subagent（新上下文）
- 两阶段审查（规范合规 → 代码质量）
- 持续执行，不频繁 check-in

#### 模型选择策略

| 任务类型 | 模型选择 | 原因 |
|----------|----------|------|
| **机械任务** | 快速/便宜模型 | 独立函数，清晰规范 |
| **集成任务** | 标准模型 | 多文件协调，需要更多上下文 |
| **架构/设计/审查** | 最强模型 | 复杂推理和专业判断 |

#### 实现者状态处理

| 状态 | 处理方式 |
|------|----------|
| `DONE` | 继续到规范合规审查 |
| `DONE_WITH_CONCERNS` | 阅读并判断是否影响正确性/范围 |
| `NEEDS_CONTEXT` | 提供缺失上下文，重新分配 |
| `BLOCKED` | 评估并升级，不强制重试 |

### 动手实践

1. **加载昨天创建的计划** — 用 executing-plans

2. **按计划逐任务执行** — 观察每个任务如何被分解和执行

3. **体验两阶段审查** — 观察 spec review 和 code quality review

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| executing-plans | /executing-plans | 执行实现计划 |
| subagent-driven-development | /subagent | 子 Agent 驱动开发 |

### 复盘问题

- 两阶段审查的意义是什么？
- 什么时候应该停止任务执行去问用户？

---

## Day 12｜代码审查

### 学习目标

- 掌握 zh-code-reviewer Skill
- 理解代码审查的维度
- 能够生成结构化的审查报告

### 核心内容

#### 代码审查维度

| 维度 | 检查内容 |
|------|----------|
| **代码规范** | 命名、格式、注释 |
| **潜在 Bug** | 空指针、越界、并发问题 |
| **性能问题** | N+1查询、内存泄漏、不必要的循环 |
| **安全漏洞** | SQL注入、XSS、硬编码密钥 |
| **设计模式** | 是否合理、是否有更好方案 |

#### 输出格式

```markdown
## 📋 代码审查报告

### 📊 总体评分：X/10

### 🔴 严重问题（必须修复）
- [文件:行号] 问题描述
  💡 修复建议：...

### 🟡 建议改进（推荐修复）
- [文件:行号] 问题描述
  💡 改进建议：...

### 🟢 亮点
- 做得好的地方

### 📝 总结
一段总结性评价
```

#### 官方 code-review 插件

`/code-review` 命令使用多 agent 并行审查：

| Agent | 职责 |
|-------|------|
| CLAUDE.md compliance | 符合项目规范 |
| Bug detection | Bug 检测 |
| Historical context | 历史上下文 |
| PR history | PR 历史 |
| Code comments | 代码注释 |

#### 审查注意事项

- 技术术语保留英文（如 null pointer、SQL injection）
- 代码示例保持原语言
- **不修改代码**，除非用户明确要求
- 先输出审查报告，再询问是否需要修复

### 动手实践

1. **找到需要审查的代码** — 用 grep + glob 定位

2. **激活 zh-code-reviewer** — 触发中文代码审查

3. **生成审查报告** — 观察输出格式

4. **（可选）使用 /code-review** — 体验官方多 agent 审查

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| zh-code-reviewer | 审查代码 | 中文代码审查 |
| requesting-code-review | /code-review | 请求代码审查 |

### 复盘问题

- 严重问题和建议改进的边界是什么？
- 代码审查应该在什么时候进行？

---

## Day 13｜分支完成与合并

### 学习目标

- 掌握 finishing-a-development-branch Skill
- 理解四种完成选项的适用场景
- 能够正确选择和执行合并策略

### 核心内容

#### finishing-a-development-branch 流程

```
1. 验证测试 — 运行测试套件，必须通过
2. 检测环境 — 确定 workspace 状态
3. 呈现选项 — 用户选择
4. 执行选择 — 按选项执行
```

**何时使用**：
当实现完成，所有测试通过，准备整合工作时。

#### 四种完成选项

| 选项 | 操作 | 注意 |
|------|------|------|
| **1. Merge Locally** | 切换分支、拉取、合并、验证测试、清理 worktree | 只在合并成功后清理 |
| **2. Push and PR** | 推送分支、创建 PR | 不清理 worktree（用户需要 PR 迭代） |
| **3. Keep As-Is** | 报告状态、保留分支 | 适合稍后处理 |
| **4. Discard** | 需要输入 "discard" 确认 | **危险操作**，会删除分支 |

#### 选项详解

**选项 1：本地合并**
```bash
git checkout <base-branch>
git pull
git merge <feature-branch>
# 验证测试
# 清理 worktree
# 删除分支
```

**选项 2：推送并创建 PR**
```bash
git push -u origin <feature-branch>
gh pr create --title "feat: ..." --body "..."
```

**选项 4：丢弃（危险）**
- 需要用户**输入 "discard" 确认**
- 不会强制删除未合并的工作
- 清理 worktree，强制删除分支

#### 环境检测

根据 workspace 状态呈现不同选项：

| 状态 | 菜单 | 清理 |
|------|------|------|
| 正常仓库 | 标准 4 选项 | 无 worktree 清理 |
| 命名分支 worktree | 标准 4 选项 | 基于来源 |
| 分离 HEAD | 减少为 3 选项（无合并） | 无清理 |

### 动手实践

1. **完成一个功能后激活** `/finishing-a-development-branch`

2. **选择"推送并创建 PR"选项**

3. **观察 PR 创建流程**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| finishing-a-development-branch | /finish | 分支完成与合并 |

### 复盘问题

- 什么情况下应该选"本地合并"，什么情况下应该选"推送并创建 PR"？
- "Discard" 选项的风险是什么？

---

## Day 14｜阶段实战：完整工作流演练

### 学习目标

完整走一遍 Superpowers 核心工作流

### 实战任务

**选择一个真实的小功能需求**，按以下顺序完成：

1. **brainstorming** — 进行设计
2. **writing-plans** — 编写实现计划
3. **subagent-driven-development** — 执行计划
4. **zh-code-reviewer** — 代码审查
5. **finishing-a-development-branch** — 完成

### 实战模板

```markdown
# 实战记录：<功能名称>

## 功能描述
<简要描述要实现的功能>

## 工作流执行记录

### 1. brainstorming
日期：
设计文档位置：
关键决策：

### 2. writing-plans
日期：
计划文档位置：
任务数量：
预计耗时：

### 3. 执行
开始时间：
结束时间：
遇到的问题：

### 4. 代码审查
审查结果：
问题数量：

### 5. 完成
合并方式：
PR 链接：
```

### 阶段复盘

| 问题 | 答案 |
|------|------|
| 哪个环节效率最低？ | |
| 是否需要调整任务粒度？ | |
| 发现了哪些改进空间？ | |
| 什么情况下设计应该重新审视？ | |

---

## 阶段二总结

### 工作流执行检查清单

| 步骤 | Skill | 执行状态 |
|------|-------|----------|
| 1. 头脑风暴 | brainstorming | □ 完成 |
| 2. 编写计划 | writing-plans | □ 完成 |
| 3. 执行计划 | subagent-driven-development | □ 完成 |
| 4. 代码审查 | zh-code-reviewer | □ 完成 |
| 5. 完成分支 | finishing-a-development-branch | □ 完成 |

### 核心原则回顾

1. **先设计后实现** — 不跳跃进代码
2. **小任务分解** — 2-5 分钟可完成
3. **两阶段审查** — 规范合规 → 代码质量
4. **YAGNI** — You Aren't Gonna Need It
5. **TDD** — 测试驱动开发（在第三阶段详细学习）

### 下一步

进入第三阶段：[PART-03.md](./PART-03.md)
质量保障专项：TDD、安全、性能、构建