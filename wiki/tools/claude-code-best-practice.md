---
Updated: 2026-04-20
Sources: Shanraisshan (2026-04-19)
Raw: ../../raw/github/2026-04-19-claude-code-best-practice.md
Confidence: 0.82
---

# Claude Code Best Practice

> **Confidence: 0.82** | 来源：GitHub 聚合仓库，非第一手，筛选后使用

## 一句话

Claude Code 最佳实践聚合仓库，汇总 Boris（官方）、Thariq 等核心开发者的实战技巧和经验。

## 核心金矿清单

### 🔥 最高价值：来自官方团队的第一手洞察

**Boris 6条（Apr 16, 2026）**

| 技巧 | 用途 | Confidence |
|------|------|------------|
| Auto Mode | 更安全的 `--dangerously-skip-permissions` 替代品 | 0.85 |
| `/fewer-permission-prompts` skill | 自动扫描可加入白名单的重复命令 | 0.80 |
| Recaps | 长任务完成摘要，回来时不用重新读过程 | 0.82 |
| Focus Mode | 隐藏中间步骤，只看结果 | 0.78 |
| Effort 层级 | low→max，智力 vs 速度权衡 | 0.85 |
| **验证模式** | 给 Claude 一个验证手段，它会迭代直到对 | 0.90 |

**Thariq 15条（Apr 16, 2026）**

| 技巧 | 用途 | Confidence |
|------|------|------------|
| Rewind 而非纠正 | `/clear` 的正确用法 | 0.85 |
| `/compact` vs `/clear` | 决策树：何时压缩 vs 清空 | 0.82 |
| Subagent | 上下文管理工具，不是并行工具 | 0.88 |
| Session 数量 | 3-5个最优 | 0.75 |

**Thariq Skills 9类（Mar 17, 2026）** — 最佳分类法

| 类型 | 对应我们的 | Confidence |
|------|-----------|------------|
| Library Reference | `miaoda-coding` / `miaoda-doc-parse` | 0.82 |
| Product Verification | `quality-checker` | 0.82 |
| Business Process | `automation` / `scheduler` | 0.82 |
| Runbooks | `systematic-debug` / `root-cause-tracing` | 0.82 |

**Agent Memory（v2.1.33）**

> **Confidence: 0.80** | 版本号来自社区反馈，待官方确认

- Subagent 有自己的持久化记忆（`memory: user/project/local`）
- 启动时注入前 200 行 MEMORY.md
- 和 CLAUDE.md 是互补关系

## 对我们的具体应用

| 来源 | 应用 | Confidence |
|------|------|------------|
| Thariq Skills 9类 | 直接映射到我们的 skill 设计 | 0.85 |
| Boris 验证模式 | 做网页类 skill 时让 subagent 截图自验 | 0.80 |
| Subagent memory | 我们的 subagent 协作机制可借鉴 | 0.78 |
| Rewind 机制 | 我们的 session 恢复机制可参考 | 0.75 |

## 资源

- 仓库：https://github.com/shanraisshan/claude-code-best-practice
- 详情：`/home/gem/workspace/agent/workspace/claude-code-best-practice/REVIEW.md`

## See Also

- [LLM Wiki Pattern](ai-methods/llm-wiki-pattern.md) — 同为知识管理方法论
- [Karpathy LLM Wiki v2](ai-methods/llm-wiki-pattern.md) — 知识图谱与置信度机制参考
