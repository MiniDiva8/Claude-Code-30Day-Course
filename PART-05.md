# 第五阶段：总结与个性化

**涵盖天数**：Day 29 - Day 30
**核心主题**：知识体系复盘、CLAUDE.md 编写、长期学习路径规划

---

## 本阶段核心理念

课程的最后阶段聚焦于：

1. **复盘整理** — 梳理30天所学，识别薄弱点
2. **个性定制** — 根据自己的需求调整工作流
3. **长期规划** — 建立持续学习的机制

---

## Day 29｜学习路径复盘

### 学习目标

- 梳理完整的知识体系
- 识别个人薄弱点
- 制定强化计划

### 核心内容

#### 知识体系检查清单

**基础技能**（Day 1-7）

| 技能 | 掌握程度 | 需要加强 |
|------|----------|----------|
| 生态概览 | □ 熟练 □ 理解 | |
| 安装配置 | □ 熟练 □ 理解 | |
| 交互模式 | □ 熟练 □ 理解 | |
| 文件操作（Read/Write/Edit） | □ 熟练 □ 理解 | |
| 搜索导航（Grep/Glob） | □ 熟练 □ 理解 | |
| 任务管理（Task/文件规划） | □ 熟练 □ 理解 | |

**核心工作流**（Day 8-14）

| 技能 | 掌握程度 | 需要加强 |
|------|----------|----------|
| brainstorming | □ 熟练 □ 理解 | |
| writing-plans | □ 熟练 □ 理解 | |
| subagent-driven-development | □ 熟练 □ 理解 | |
| zh-code-reviewer | □ 熟练 □ 理解 | |
| finishing-a-development-branch | □ 熟练 □ 理解 | |

**质量保障**（Day 15-21）

| 技能 | 掌握程度 | 需要加强 |
|------|----------|----------|
| TDD（tdd-workflow） | □ 熟练 □ 理解 | |
| 构建修复（build-fix） | □ 熟练 □ 理解 | |
| 性能分析（perf-profiler） | □ 熟练 □ 理解 | |
| 安全审查（security-review） | □ 熟练 □ 理解 | |
| 前端设计（frontend-design） | □ 熟练 □ 理解 | |
| Diff 审查（local-diff-review） | □ 熟练 □ 理解 | |

**高级技能**（Day 22-28）

| 技能 | 掌握程度 | 需要加强 |
|------|----------|----------|
| 复杂项目规划（planning-with-files） | □ 熟练 □ 理解 | |
| 子 Agent 并行开发 | □ 熟练 □ 理解 | |
| API 测试（api-tester） | □ 熟练 □ 理解 | |
| E2E 测试（e2e-test-generator） | □ 熟练 □ 理解 | |
| 预提交审查（pre-commit-review） | □ 熟练 □ 理解 | |
| MCP 扩展 | □ 熟练 □ 理解 | |
| 自定义 Skill 编写 | □ 熟练 □ 理解 | |

#### 个人强化计划模板

```markdown
# 个人强化计划

## 当前水平评估
- 强项：...
- 弱项：...

## 需要加强的 Top 3 技能
1. **技能名称**：当前状态 → 目标状态
   行动计划：
   - [ ] ...
   - [ ] ...

2. **技能名称**：...
3. **技能名称**：...

## 日常工作流定制
```
早上：
中午：
下午：
```

## 应用场景优先级
1. 个人项目（练习用）
2. 工作项目（实战）
3. 团队协作（分享）
```

#### 常见薄弱点及解决方案

| 薄弱点 | 原因 | 解决方案 |
|--------|------|----------|
| 任务粒度太大 | 缺乏分解经验 | 多用 writing-plans 练习 |
| 设计跳步骤 | 急于实现 | 强制 brainstorming 先行 |
| 测试覆盖率低 | TDD 习惯未建立 | 从简单函数开始练习 TDD |
| 安全意识不足 | 缺乏系统学习 | 重点学习 OWASP Top 10 |
| 性能优化缺失 | 缺乏量化思维 | 从 perf-profiler 报告开始 |

### 动手实践

1. **完成上面的检查清单**

2. **写出你的 Top 3 强化技能**

3. **制定个人强化计划**

### 复盘问题

- 30天学习后，你最大的变化是什么？
- 哪个工作流对你帮助最大？

---

## Day 30｜持续学习资源与 CLAUDE.md 编写

### 学习目标

- 了解持续学习的资源
- 掌握 CLAUDE.md 编写最佳实践
- 为自己最重要的项目编写 CLAUDE.md

### 核心内容

#### 持续学习资源

| 资源 | 地址 | 说明 |
|------|------|------|
| **GitHub 仓库** | github.com/anthropics/claude-code | 官方源码，21.8万星 |
| **官方文档** | code.claude.com/docs | 最新文档 |
| **Discord 社区** | anthropic.com/discord | Claude 开发者社区 |
| **Superpowers** | github.com/obra/superpowers | 开发方法论，21.8万星 |
| **CHANGELOG** | 仓库中 CHANGELOG.md | 版本更新历史 |

#### 关注更新的方式

**订阅 Release 通知**：
```bash
# 使用 GitHub CLI
gh repo watch anthropics/claude-code

# 或访问
https://github.com/anthropics/claude-code/releases
```

**检查更新**：
```bash
claude update
```

**版本查询**：
```bash
claude --version
```

#### CLAUDE.md 简介

`CLAUDE.md` 是项目级指令文件，Claude Code 会话开始时自动加载。

**作用**：
- 为 Claude 提供项目上下文
- 定义项目特定的规范
- 设置默认行为和偏好

#### CLAUDE.md 最佳实践

**位置**：项目根目录

**基本结构**：
```markdown
# 项目名称

## 技术栈
- 框架/语言/工具

## 项目结构
- 目录结构和用途

## 开发规范
- 编码规范
- Git 工作流
- 测试要求

## Claude 使用偏好
- 使用的 Skills
- 工作流偏好
- 禁忌事项
```

**高级示例**：
```markdown
# MyProject

## 技术栈
- Next.js 14 + TypeScript
- Prisma ORM
- PostgreSQL
- Tailwind CSS

## 项目结构
```
src/
  app/          # Next.js App Router
  components/   # React 组件
  lib/          # 工具函数
  db/           # 数据库 schema 和迁移
```

## 开发规范

### Git 工作流
- 从 main 创建功能分支
- 提交信息遵循 Conventional Commits
- PR 必须通过 CI

### 代码规范
- TypeScript strict 模式
- ESLint + Prettier
- 组件放在 src/components/

### 测试要求
- 单元测试覆盖率 > 80%
- 集成测试覆盖 API 端点
- E2E 测试覆盖关键用户流程

## Claude 使用偏好

### 默认 Skills
- 使用 /brainstorming 进行功能设计
- 使用 /tdd-workflow 实现新功能
- 使用 /security-review 检查 API 端点

### 禁忌事项
- 不要直接写入生产代码
- 不要跳过测试
- 不要忽略 linting 警告
```

#### 编写 CLAUDE.md 的时机

| 时机 | 说明 |
|------|------|
| **新项目开始** | 一开始就定义规范 |
| **加入新团队** | 理解团队规范后编写 |
| **项目重构** | 更新技术栈和架构 |
| **Claude 表现不佳** | 发现上下文缺失时补充 |

### 动手实践

1. **为你当前最重要的项目编写 CLAUDE.md**

2. **包含以下部分**：
   - 技术栈
   - 项目结构
   - 开发规范
   - Claude 使用偏好

3. **在 Claude 会话中测试效果**：
   - 观察 Claude 是否遵循你的规范
   - 根据需要调整

### 复盘问题

- CLAUDE.md 和普通的 README 有什么区别？
- 你的 CLAUDE.md 中最重要的部分是什么？

---

## 课程总结

### 30天学习成果

恭喜你完成了30天的 Claude Code 系统化学习！

**你学到了什么**：

| 阶段 | 核心收获 |
|------|----------|
| **第一阶段** | 掌握 Claude Code 基础工具和使用方式 |
| **第二阶段** | 建立 Superpowers 开发工作流 |
| **第三阶段** | 建立质量保障意识和技能 |
| **第四阶段** | 掌握高级技能和定制能力 |
| **第五阶段** | 完成知识梳理和个性化定制 |

### 继续成长

**建议的下一步**：

1. **在实际项目中应用** — 把学到的 Skills 用在真实项目中
2. **创建自己的 Skills** — 根据你的工作流程定制 Skills
3. **参与社区** — 加入 Discord 社区，与其他开发者交流
4. **关注更新** — 定期查看 CHANGELOG，学习新功能

### 资源汇总

| 资源 | 地址 |
|------|------|
| Claude Code GitHub | github.com/anthropics/claude-code |
| 官方文档 | code.claude.com/docs |
| Discord 社区 | anthropic.com/discord |
| Superpowers | github.com/obra/superpowers |
| 你的 CLAUDE.md | 在你项目根目录 |

---

*课程完成日期：2026-06-05*
*基于版本：v2.1.163 (2026-06-04)*