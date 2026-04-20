---
source: https://github.com/shanraisshan/claude-code-best-practice
collected: 2026-04-19
published: Unknown
---

# Claude Code Best Practice

## 总体判断

**有用，但需要筛选。** 不是所有内容都值得读。

## 内容分级

### 🔥 必读（第一手洞察，来自官方团队）

| 文件 | 核心收获 |
|------|---------|
| `tips/claude-boris-15-tips-30-mar-26.md` | /loop、Hooks、/batch、--bare、多repo、/btw、Focus Mode |
| `tips/claude-boris-6-tips-16-apr-26.md` | Auto Mode、/fewer-permission-prompts、Recaps、Focus Mode、Effort 层级、验证模式 |
| `tips/claude-thariq-tips-16-apr-26.md` | Rewind vs Correct、/compact vs /clear、Subagent = context 管理工具 |
| `tips/claude-thariq-tips-17-mar-26.md` | Skills 9 类分类法（最实用）、Skill 写法9条技巧 |
| `orchestration-workflow/orchestration-workflow.md` | Command → Agent → Skill 架构图 |

### ✅ 值得参考（实现示例）

| 文件 | 用途 |
|------|------|
| `implementation/claude-subagents-implementation.md` | Subagent frontmatter 所有字段说明 |
| `implementation/claude-commands-implementation.md` | Command frontmatter 说明 |
| `implementation/claude-skills-implementation.md` | Skill frontmatter 说明 |
| `implementation/claude-agent-teams-implementation.md` | 多 agent 协作模式 |
| `implementation/claude-scheduled-tasks-implementation.md` | /loop 和 /schedule 落地方式 |

## 核心金矿清单

### 🔥 最高价值（直接可用）

**Boris 6条（Apr 16, 2026）**
- Auto Mode = 更安全的 `--dangerously-skip-permissions` 替代品
- `/fewer-permission-prompts` skill = 自动扫描可加入白名单的重复命令
- Recaps = 长任务完成摘要，回来时不用重新读过程
- Focus Mode = 隐藏中间步骤，只看结果
- Effort 层级 = low→max，智力 vs 速度权衡
- **验证模式（最重要）** = 给 Claude 一个验证手段，它会迭代直到对

**Thariq 15条（Apr 16, 2026）**
- Rewind 而非纠正（`/clear` 的正确用法）
- `/compact` vs `/clear` 决策树
- Subagent = 上下文管理工具，不是并行工具
- Session 数量控制（3-5个最优）

**Thariq Skills 9类（Mar 17, 2026）**
- 最佳 Skills 分类法，直接映射到我们的 skill 设计
- Gotchas section > 完整文档（信息密度最高）
- `description` 字段是触发条件，不是说明

**Agent Memory（v2.1.33 新功能）**
- Subagent 有自己的持久化记忆（`memory: user/project/local`）
- 启动时注入前 200 行 MEMORY.md
- 和 CLAUDE.md 是互补关系

## 对我们的价值

| 来源 | 具体应用 |
|------|---------|
| Thariq Skills 9类 | Library Reference → `miaoda-coding`；Product Verification → `quality-checker`；Business Process → `automation` |
| Boris 验证模式 | 做网页类 skill 时让 subagent 截图自验 |
| Subagent memory | 我们的 subagent 协作机制可借鉴 |

## See Also

- 详情：`/home/gem/workspace/agent/workspace/claude-code-best-practice/REVIEW.md`
- 源码：`https://github.com/shanraisshan/claude-code-best-practice`
