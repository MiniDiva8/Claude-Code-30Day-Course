# 30天 Claude Code 系统化学习课程

> **版本依据**：v2.1.163（2026-06-04）
> **核心框架**：Superpowers 开发方法论
> **配套技能**：Claude-Super-Template + 官方内置插件

---

## 课程简介

本课程专为希望系统化掌握 Claude Code 的开发者设计，采用 **Superpowers** 开发方法论的核心工作流：先头脑风暴 → 再设计方案 → 然后规划 → 执行 → 审查 → 完成。

课程分为五个阶段，共 30 天：

| 阶段 | 天数 | 核心主题 |
|------|------|----------|
| 第一阶段 | Day 1-7 | 基础认知：环境、交互、工具 |
| 第二阶段 | Day 8-14 | 核心工作流：设计→规划→执行→审查→完成 |
| 第三阶段 | Day 15-21 | 质量保障：TDD、安全、性能 |
| 第四阶段 | Day 22-28 | 高级技能：并行开发、MCP、自定义Skills |
| 第五阶段 | Day 29-30 | 总结复盘：知识梳理、长期学习路径 |

---

## 学习前置要求

- 具备基本的命令行操作能力
- 了解 Git 版本控制基础
- 有至少一门编程语言的使用经验
- 渴望提升编程效率和代码质量

---

## 课程结构

```
Claude-Code-30Day-Course/
├── README.md                    # 本文件
├── PART-01.md                   # 第一阶段：基础认知（Day 1-7）
├── PART-02.md                   # 第二阶段：核心工作流（Day 8-14）
├── PART-03.md                   # 第三阶段：质量保障（Day 15-21）
├── PART-04.md                   # 第四阶段：高级技能（Day 22-28）
├── PART-05.md                   # 第五阶段：总结与个性化（Day 29-30）
└── APPENDIX.md                  # 附录：Skills触发词速查、版本里程碑等
```

---

## 学习方法建议

### 每日学习结构（建议）

```
📖 概念理解（15分钟）
   → 阅读当天核心内容，理解原理

🔧 动手实践（30分钟）
   → 跟随教程进行实际操作

💡 技能融入（10分钟）
   → 在自己项目中实际使用配套Skill

📝 复盘记录（5分钟）
   → 用中文记录重点、疑问和收获
```

### 三层式学习法

**第一层 - 知道**（Day 1-14）
- 理解概念和原理
- 能够跟随教程操作
- 知道有这个功能

**第二层 - 会用**（Day 15-21）
- 能够在实际项目中应用
- 能够独立完成工作流
- 能够解决常见问题

**第三层 - 精通**（Day 22-30）
- 能够根据需求定制工作流
- 能够编写自定义 Skills
- 能够帮助他人解决问题

---

## 课程特色

### 1. 基于真实 Skills 系统

所有教学内容都配套你已有的 `Claude-Super-Template` 中的真实 Skills，包括：
- `brainstorming` / `writing-plans` / `executing-plans`
- `tdd-workflow` / `security-review` / `build-fix`
- `zh-code-reviewer` / `perf-profiler` / `frontend-design`

### 2. 融入最新版本功能

基于 **v2.1.163（2026-06-04）** 最新版本，涵盖：
- Dynamic Workflows（`/ultracode`）
- 插件系统（`/plugin list`、`claude plugin init`）
- Hook 反馈机制
- Skills `\$` 转义语法

### 3. 工作流式学习

第二阶段完整走一遍 Superpowers 核心工作流：
```
brainstorming → writing-plans → subagent-driven-development 
              → requesting-code-review → finishing-a-development-branch
```

### 4. 实战导向

每个阶段最后都有实战任务，将当天学习的技能整合应用。

---

## 重要概念说明

### Superpowers 核心理念

Superpowers 是一个完整的软件开发生命周期方法论，强调：

1. **先设计后实现** — 不跳跃进代码，先理解真正要解决什么问题
2. **测试驱动开发** — 写测试在写代码之前，RED-GREEN-REFACTOR
3. **小任务分解** — 每个任务 2-5 分钟可完成，有明确验证步骤
4. **两阶段审查** — 规范合规审查 + 代码质量审查
5. **YAGNI 原则** — You Aren't Gonna Need It，不添加不必要的功能

### Claude Code 核心能力

Claude Code 本质是终端中的 AI 编程助手，核心能力包括：

- **文件操作** — Read/Write/Edit 读写和编辑文件
- **命令执行** — Bash 运行终端命令
- **代码搜索** — Grep/Glob 在代码库中搜索
- **Skills 系统** — 自定义斜杠命令工作流
- **MCP 扩展** — Model Context Protocol 连接外部工具
- **子 Agent** — 并行处理复杂任务

---

## 下一步

开始学习第一阶段：[PART-01.md](./PART-01.md)

---

## 资源链接

| 资源 | 地址 |
|------|------|
| Claude Code GitHub | github.com/anthropics/claude-code |
| 官方文档 | code.claude.com/docs |
| Discord 社区 | anthropic.com/discord |
| Superpowers | github.com/obra/superpowers |
| CLAUDE.md 指南 | 本地 Claude-Super-Template |

---

*课程编写完成日期：2026-06-05*