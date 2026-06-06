# 第三阶段：质量保障专项

**涵盖天数**：Day 15 - Day 21
**核心主题**：TDD 测试驱动开发 → 构建错误修复 → 性能分析 → 安全审查 → 前端设计 → Diff 审查

---

## 本阶段核心理念

质量不是事后检查，而是贯穿整个开发过程。

本阶段聚焦四个核心质量维度：
- **正确性** — 通过 TDD 确保功能正确
- **可靠性** — 通过构建修复确保零错误
- **性能** — 通过性能分析优化瓶颈
- **安全性** — 通过安全审查防止漏洞

---

## Day 15｜测试驱动开发（TDD）

### 学习目标

- 理解 TDD 的核心理念（RED-GREEN-REFACTOR）
- 掌握 tdd-workflow Skill
- 能够编写符合 TDD 原则的测试用例

### 核心内容

#### TDD 核心理念

> **写测试在写代码之前**

TDD 不仅仅是一种测试方法，更是一种**设计方法**：
- 迫使你在写代码前思考接口设计
- 帮助你写出更可测试的代码
- 给出快速反馈，防止回归

#### RED-GREEN-REFACTOR 循环

```
RED     → 写一个失败测试，看它fail
GREEN   → 写最小代码，让测试pass
REFACTOR → 重构改进代码，保持测试pass
RED     → 回到第一步
```

#### 覆盖率要求

| 测试类型 | 要求 | 说明 |
|----------|------|------|
| **Unit Tests** | 最低 80% | 纯函数、组件逻辑 |
| **Integration Tests** | 配合覆盖 | API、数据库操作 |
| **E2E Tests** | 关键路径 | Playwright，核心用户流程 |

#### 用户故事格式

```
As a [role], I want [action], so that [benefit]
```

**示例**：
```
As a user, I want to reset my password, so that I can regain access if I forget it
```

#### 测试用例设计

**典型结构**：
```typescript
describe('Feature', () => {
  it('handles normal case', async () => { /* happy path */ })
  it('handles empty input gracefully', async () => { /* edge case */ })
  it('handles errors properly', async () => { /* error path */ })
})
```

**边界情况**：
- null、undefined、空值
- 极大值、极小值
- 并发情况
- 超时情况

### 动手实践

1. **选择一个简单函数**（如计算器函数）

2. **写 3 个测试用例**：
   - 正常情况
   - 边界情况（除零、负数）
   - 错误情况

3. **运行测试** — 观察测试失败（RED）

4. **写最小代码** — 让测试通过（GREEN）

5. **重构** — 改进代码质量，保持测试通过（REFACTOR）

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| tdd-workflow | TDD | 测试驱动开发 |

### 复盘问题

- TDD 和"先写代码后补测试"的本质区别是什么？
- 什么情况下 TDD 可能过度？

---

## Day 16｜构建错误自动修复

### 学习目标

- 掌握 build-fix Skill 的四阶段流程
- 能够分类和优先处理构建错误
- 理解"最小改动"原则

### 核心内容

#### build-fix 四阶段流程

```
Phase 1: Scan     → 运行构建命令，找到错误
Phase 2: Classify  → 分类错误类型
Phase 3: Fix      → 一次只修一个，最小改动
Phase 4: Validate → 验证构建和测试通过
```

#### Phase 1: Scan

**根据项目类型选择构建命令**：

| 项目类型 | 构建命令 |
|----------|----------|
| TypeScript | `npx tsc --noEmit` |
| JavaScript | `npm run build` 或 `node --check` |
| Python | `python -m py_compile <files>` |
| Go | `go build ./...` |
| Rust | `cargo check` |

#### Phase 2: Classify

| 类别 | 示例 | 优先级 |
|------|------|--------|
| **Syntax** | 缺少括号、分号、未闭合字符串 | 高 |
| **Type** | TS2322, TS2345, 类型不匹配 | 高 |
| **Import** | 模块未找到、循环依赖、路径错误 | 高 |
| **Deprecated** | API 已在新版本中移除 | 中 |
| **Test Fail** | 断言错误、超时、快照不匹配 | 高 |

#### Phase 3: Fix

**最小改动原则**：

| 原则 | 说明 |
|------|------|
| **One error at a time** | 一次只修复一个错误 |
| **MINIMAL change** | 最小改动解决该错误 |
| **NO refactoring** | 不重构周围代码 |
| **NO business logic change** | 不改变业务逻辑 |
| **BUILD after EACH fix** | 每次修复后立即验证 |

#### Phase 4: Validate

1. 重新运行完整构建 → 必须通过
2. 运行测试套件 → 必须通过
3. 运行 linter → 没有新的警告

#### 输出格式

```
🔍 Scanned: 142 files, 8 errors found

✅ TS2322 (src/user.ts:23) — Fixed: added null check
✅ TS2345 (src/api.ts:67) — Fixed: updated type to `User | null`
✅ Import (src/app.ts:5) — Fixed: corrected import path
⚠️  TS6133 (src/utils.ts:12) — Skipped: unused variable (may be intentional)

Build: PASSED ✅ | Tests: 342/342 ✅
```

### 动手实践

1. **在代码中引入一个 TypeScript 类型错误**

2. **运行 build-fix 流程**：
   - Phase 1: 运行 `npx tsc --noEmit`
   - Phase 2: 分类错误
   - Phase 3: 最小改动修复
   - Phase 4: 验证

3. **验证构建和测试通过**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| build-fix | build fix | 编译报错修复 |

### 复盘问题

- 为什么一次只修一个错误而不是一起修？
- 什么情况下应该跳过某个错误？

---

## Day 17｜性能分析与优化

### 学习目标

- 掌握 perf-profiler Skill
- 能够在代码级、数据库级、网络级、前端级进行分析
- 能够生成量化的性能报告

### 核心内容

#### 分析维度

| 维度 | 分析内容 |
|------|----------|
| **代码级** | 算法复杂度、内存使用、同步/异步阻塞、循环优化 |
| **数据库级** | N+1查询、缺失索引、慢查询、连接池 |
| **网络级** | 请求合并、缓存策略、压缩、懒加载 |
| **前端级** | 打包体积、首屏加载、重渲染、图片优化 |

#### 代码级分析

**算法复杂度**：
```typescript
// O(n²) → O(n) 优化示例
// 之前：嵌套循环查找
for (let i = 0; i < items.length; i++) {
  for (let j = 0; j < items.length; j++) {
    if (items[i].id === items[j].id) { /* ... */ }
  }
}

// 之后：使用哈希表
const map = new Map(items.map(item => [item.id, item]));
```

**内存泄漏检测**：
- 不必要的对象创建
- 事件监听器未清理
- 闭包引用

#### 数据库级分析

**N+1 查询检测**：
```sql
-- N+1：执行 N+1 次查询
SELECT * FROM users;
SELECT * FROM orders WHERE user_id = 1;
SELECT * FROM orders WHERE user_id = 2;
-- ...

-- 优化：JOIN 单次查询
SELECT u.*, o.* FROM users u LEFT JOIN orders o ON u.id = o.user_id;
```

#### 性能报告格式

```markdown
## ⚡ 性能分析报告

### 🔴 关键瓶颈（影响 >50%）
1. [文件:行号] 问题描述
   当前：O(n²) 嵌套循环，1000条数据耗时 ~500ms
   优化方案：使用哈希表，O(n²) → O(n)
   预期收益：~500ms → ~5ms（100x提升）

### 🟡 次要问题
...

### 📊 预期收益汇总
- 优化前：~Xms
- 优化后：~Yms
- 提升：Z%
```

### 动手实践

1. **找一个性能关键函数**（如列表搜索、批量处理）

2. **用 perf-profiler 分析瓶颈**

3. **生成量化报告**

4. **实施优化并验证效果**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| perf-profiler | 性能优化 | 性能分析定位瓶颈 |

### 复盘问题

- 什么情况下算法优化收益最大？
- 数据库级优化和代码级优化哪个更优先？

---

## Day 18｜安全审查

### 学习目标

- 掌握 security-review Skill
- 理解 OWASP Top 10 重点漏洞
- 能够在开发中嵌入安全检查

### 核心内容

#### 安全检查清单

| 类别 | 检查项 |
|------|--------|
| **Secrets** | 无硬编码密钥，所有 secrets 在环境变量，.env.local 在 .gitignore |
| **Input Validation** | 用户输入有 schema 验证，文件上传有类型/大小限制 |
| **SQL Injection** | 使用参数化查询，无字符串拼接 SQL |
| **Auth** | tokens 在 httpOnly cookies，有权限检查 |
| **XSS** | 用户内容有消毒，配置 CSP headers |
| **CSRF** | 有 CSRF token，SameSite=Strict |
| **Rate Limiting** | 所有 API 端点有速率限制 |

#### OWASP Top 10（2021）

| 排名 | 漏洞类型 | 说明 |
|------|----------|------|
| A01 | Broken Access Control | 访问控制失效 |
| A02 | Cryptographic Failures | 加密失败 |
| A03 | Injection | 注入攻击 |
| A04 | Insecure Design | 不安全设计 |
| A05 | Security Misconfiguration | 安全配置错误 |
| A06 | Vulnerable Components | 脆弱组件 |
| A07 | Auth Failures | 认证失败 |
| A08 | Data Integrity Failures | 数据完整性失败 |
| A09 | Logging Failures | 日志记录失败 |
| A10 | SSRF | 服务端请求伪造 |

#### 常见安全漏洞示例

**SQL Injection（反面）**：
```python
# 危险！
query = f"SELECT * FROM users WHERE name = '{user_input}'"
```

**SQL Injection（正确）**：
```python
# 安全：参数化查询
cursor.execute("SELECT * FROM users WHERE name = %s", (user_input,))
```

**XSS（反面）**：
```javascript
// 危险！
element.innerHTML = userInput;
```

**XSS（正确）**：
```javascript
// 安全：使用 textContent 或消毒
element.textContent = userInput;
// 或使用 DOMPurify
element.innerHTML = DOMPurify.sanitize(userInput);
```

### 动手实践

1. **用 security-review 检查一个 API endpoint**

2. **识别所有用户输入点**

3. **验证是否有足够的验证和消毒**

4. **生成安全审查报告**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| security-review | 安全检查 | 安全审查 |

### 复盘问题

- OWASP Top 10 中哪个漏洞最常见？
- 安全检查应该在开发哪个阶段进行？

---

## Day 19｜前端界面设计

### 学习目标

- 掌握 frontend-design Skill
- 理解"差异化设计"理念
- 能够生成独特的前端界面

### 核心内容

#### 设计思维流程

| 步骤 | 问题 | 示例 |
|------|------|------|
| **Purpose** | 解决什么问题？谁使用？ | 管理员仪表板，面向技术背景较弱的管理员 |
| **Tone** | 选择风格极端 | 极简主义 vs 极繁主义 vs 复古 |
| **Constraints** | 技术限制 | React + Tailwind，必须支持移动端 |
| **Differentiation** | 唯一记忆点 | 毛玻璃效果 + 渐变动画 |

#### 美学指南

| 维度 | 避免 | 推荐 |
|------|------|------|
| **Typography** | Arial、Inter、系统字体 | 独特衬线/无衬线字体组合 |
| **Color** | 紫色渐变配白底，均匀分布 | CSS 变量，主色+强调色 |
| **Motion** | 零散微交互 | CSS 动画，页面加载时 Orchestrated |
| **Layout** | 传统对称栅格 | 不对称、Overlap、大量留白 |
| **Background** | 纯色平板 | 纹理、渐变、几何图案 |

#### 差异化设计方向

| 风格 | 特点 | 适用场景 |
|------|------|----------|
| **Brutalist** | 粗糙、原始、功能主义 | 创意项目、个人网站 |
| **Minimalist** | 克制、精确、大量留白 | 企业级产品、高端品牌 |
| **Retro-Futuristic** | 复古+科技感 | 游戏相关、创意项目 |
| **Editorial** | 杂志排版、强字体层次 | 内容平台、博客 |
| **Organic/Natural** | 柔和曲线、自然纹理 | 健康、环保品牌 |

#### 避免"AI Slop"美学

**典型 AI Slop 特征**：
- 系统字体（Inter、Roboto、Arial）
- 紫色渐变配白底
- 圆角卡片 + 阴影
- 图标库随机混用
- 通用 hero section

### 动手实践

1. **选择一个小型前端项目**（如 landing page、登录页）

2. **用 frontend-design 设计** — 指定风格方向

3. **生成完整 HTML/CSS** — 不使用 Tailwind 等框架

4. **对比 AI Slop** — 识别哪些是应该避免的

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| frontend-design | /frontend | 前端界面设计 |

### 复盘问题

- 什么是"AI Slop"美学？如何避免？
- 差异化设计和功能性哪个更重要？

---

## Day 20｜本地 Diff 审查

### 学习目标

- 掌握 local-diff-review Skill
- 理解 Git diff 在代码审查中的作用
- 能够结合 Git 工作流进行审查

### 核心内容

#### 本地 Diff 审查流程

```
1. 查看当前 unstaged changes（git diff）
2. 查看 staged changes（git diff --staged）
3. 分析每个变更的目的和影响
4. 检查一致性和最佳实践
5. 提出改进建议
```

#### Git Diff 命令

```bash
git diff              # unstaged changes
git diff --staged    # staged changes
git diff HEAD        # 所有 changes（staged + unstaged）
git diff main..分支   # 两个分支间的差异
```

#### 审查重点

| 方面 | 检查内容 |
|------|----------|
| **目的性** | 每个变更是否都有明确目的？ |
| **一致性** | 是否符合现有代码风格？ |
| **测试** | 是否有对应的测试变更？ |
| **文档** | 是否有需要更新的文档？ |
| **安全性** | 是否有新引入的安全问题？ |

#### 与 Git 流程结合

**Pre-commit 审查**：
- 提交前检查变更
- 确保变更可追溯
- 验证测试覆盖

**PR 审查**：
- 对比 main 分支的变更
- 整体审查架构影响
- 检查回归风险

### 动手实践

1. **做一些代码变更**（修改一个函数、添加一个新功能）

2. **用 git diff 查看变更**：
   ```bash
   git diff
   ```

3. **用 local-diff-review 审查这些变更**

4. **观察审查结果和建议**

### 配套 Skills

| Skill | 触发词 | 用途 |
|-------|--------|------|
| local-diff-review | /diff | 本地 Diff 审查 |

### 复盘问题

- 本地 diff 审查和完整代码审查有什么区别？
- 什么情况下 diff 变更需要特别注意？

---

## Day 21｜阶段实战：功能模块质量保障

### 学习目标

整合 TDD + security-review + build-fix + zh-code-reviewer 完成一个功能模块

### 实战任务

**选择一个需要 CRUD 的功能模块**（如"用户管理"、"文章发布"），完成以下流程：

1. **TDD** — 用 tdd-workflow 先写测试
2. **实现** — 用最小代码让测试通过
3. **安全** — 用 security-review 检查输入验证和敏感数据
4. **构建** — 用 build-fix 确保零错误
5. **审查** — 用 zh-code-reviewer 完整审查

### 实战模板

```markdown
# 功能模块质量保障实战：<模块名称>

## 模块概述
<功能描述>

## TDD 执行记录
- 测试用例数量：
- 覆盖率：
- 遇到的问题：

## 安全检查结果
- 输入验证点：
- 发现的安全问题：
- 修复方案：

## 构建检查结果
- 错误数量：
- 修复的错误：
- 跳过的错误（原因）：

## 代码审查结果
- 严重问题：
- 建议改进：
- 亮点：

## 最终状态
□ 功能正确 □ 安全 □ 构建通过 □ 代码质量合格
```

### 阶段复盘

| 问题 | 答案 |
|------|------|
| TDD 在这个模块中带来多大价值？ | |
| 安全问题发现了多少？ | |
| build-fix 节省了多少调试时间？ | |
| 四个 Skill 哪个最有用？ | |

---

## 阶段三总结

### 质量保障检查清单

| 维度 | Skill | 检查项 |
|------|-------|--------|
| 正确性 | tdd-workflow | 单元测试、集成测试、E2E 测试 |
| 可靠性 | build-fix | 零构建错误、零类型错误 |
| 性能 | perf-profiler | 算法优化、数据库优化、资源使用 |
| 安全性 | security-review | 输入验证、加密、权限控制 |

### 下一步

进入第四阶段：[PART-04.md](./PART-04.md)
高级技能：并行开发、MCP 集成、自定义 Skills