# Wiki Index

> Last updated: 2026-04-20

## AI Methods（AI 方法论）

| Article | Summary | Updated | Confidence |
|---------|---------|---------|------------|
| [llm-wiki-pattern](ai-methods/llm-wiki-pattern.md) | LLM Wiki 范式：LLM 是编译器，原始资料是源码，Wiki 是编译产物；v2 新增置信度/知识图谱/遗忘机制 | 2026-04-20 | 0.92 |

## Tools（工具）

| Article | Summary | Updated | Confidence |
|---------|---------|---------|------------|
| [claude-code-best-practice](tools/claude-code-best-practice.md) | Claude Code 最佳实践：Boris 6条/Thariq 15条/Skills 9类分类法；验证模式/Subagent/Agent Memory 高价值 | 2026-04-20 | 0.82 |

## Knowledge Management（知识管理）

| Article | Summary | Updated | Confidence |
|---------|---------|---------|------------|
| [getnotes-workflow](knowledge-management/getnotes-workflow.md) | Get笔记+MCP+Skill 双轨工作流：手机随手记→AI无缝加工；对我们价值：Skill 双轨思路 | 2026-04-20 | 0.72 |

## 知识图谱实体（.entities.json）

| Entity | Type | Confidence | Key Relations |
|--------|------|------------|---------------|
| LLM Wiki | Concept | 0.92 | contrastsWith RAG |
| LLM Wiki v2 | Concept | 0.88 | extends LLM Wiki |
| RAG | Concept | 0.90 | contrastedBy LLM Wiki |
| Boris Tips | Collection | 0.85 | Claude Code官方 |
| Thariq Tips | Collection | 0.82 | Claude Code贡献者 |
| Skills 9类 | Taxonomy | 0.88 | 最佳Skill分类法 |
| 验证模式 | Feature | 0.90 | Claude Code最高价值功能 |
| Subagent | Feature | 0.88 | 上下文管理工具 |
| Get笔记 | App | 0.72 | MCP+Skill双轨 |
| 巨海课程 | Business | 0.75 | 成杰，商业真经 |
| 王冲课程 | Business | 0.72 | 今智塔，vs巨海竞争 |

## 待 ingest（待处理）

| Source | Status |
|--------|--------|
| 巨海课程研究（WeChat/今日资讯） | 🔔 待收集正文 |
| 王冲课程研究 | 🔔 待收集正文 |
| 今日资讯中的其他内容 | 🔔 按需处理 |

## 归档内容（Archived）

| Source | Last Access | Reason |
|--------|-------------|--------|
| — | — | 暂无归档 |

# Wiki Log

> Append-only operation log

---

## [2026-04-19] init | LLM Wiki initialized

- System: Karpathy LLM Wiki established under /home/gem/workspace/agent/workspace/llm-wiki/
- Structure: raw/, wiki/, SKILL.md
- Initialized by: 薛沁的 OpenClaw

---

## [2026-04-19] ingest | Karpathy LLM Wiki 原文

- Raw: raw/2026-04-19-karpathy-llm-wiki.md
- Article: wiki/ai-methods/llm-wiki-pattern.md
- Updated: wiki/index.md

---

## [2026-04-19] ingest | Claude Code Best Practice

- Raw: raw/github/2026-04-19-claude-code-best-practice.md
- Article: wiki/tools/claude-code-best-practice.md
- Updated: wiki/index.md

---

## [2026-04-19] ingest | Get笔记+Obsidian+MCP

- Raw: raw/wechat/2026-04-19-getnotes-obsidian-mcp.md
- Article: wiki/knowledge-management/getnotes-workflow.md
- Updated: wiki/index.md

---

## [2026-04-20] upgrade | 升级到 LLM Wiki v2

- **SKILL.md** → 重写为 v2，加入置信度评分、知识图谱、遗忘机制、consolidation tiers
- **ai-methods/llm-wiki-pattern.md** → 升级置信度标注，整合 v2 内容
- **tools/claude-code-best-practice.md** → 升级置信度标注
- **knowledge-management/getnotes-workflow.md** → 升级置信度标注
- **新建 .entities.json** → 知识图谱层，18个实体，涵盖概念/工具/人物/企业
- **index.md** → 加入 Confidence 列和知识图谱实体索引
- **log.md** → 追加本次升级记录
- Upgraded by: 薛沁的 OpenClaw

---

## [2026-04-20] ingest | 巨海课程研究

- Sources: Web search results
- Topics: 巨海方法论、价格、王冲对比、推广渠道
- Articles updated: （研究结论已整合到 conversation context，暂未形成独立 wiki 页面）
- Note: 巨海课程相关信息暂存于 conversation，待有完整 source 时正式 ingest

---
