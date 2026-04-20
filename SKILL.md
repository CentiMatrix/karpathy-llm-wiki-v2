---
name: karpathy-llm-wiki-v2
description: Use when building or maintaining a personal LLM-powered knowledge base (v2). Triggers: ingesting sources, querying wiki knowledge, linting wiki quality, upgrading to v2, 'add to wiki', 'what do I know about', 'LLM wiki', 'Karpathy wiki', or any knowledge base operation.
version: 2.0
extends: karpathy-llm-wiki-v1
---

# LLM Wiki v2 — 知识编译系统

Build and maintain a personal knowledge base using LLMs. Triggers on any mention of 'LLM wiki', 'Karpathy wiki', 'add to wiki', 'what do I know about', ingesting sources, or knowledge base operations.

> **v2 核心升级：** 知识有生命周期、实体带置信度、Wiki 是知识图谱、簿记全自动化。

---

## 核心理念

> "停止重复推导，开始编译。"
> "The Memex is finally buildable. Not because we have better documents or better search, but because we have librarians that actually do the work."

| 旧范式 | v2 范式 |
|--------|---------|
| RAG：检索后遗忘 | Wiki：积累并复合 |
| 所有知识永续等效 | 知识有置信度生命周期 |
| 扁平页面 | 带类型的知识图谱 |
| 手动维护 | 事件驱动自动化 |

---

## 架构（v2）

### 四层架构

```
┌─────────────────────────────────────────────────────┐
│  Schema Layer (CLAUDE.md / SKILL.md)                │
│  定义实体类型、关系、ingest 规则、质量标准           │
├─────────────────────────────────────────────────────┤
│  Wiki Layer (wiki/)                                 │
│  LLM 编译的知识文章 + 实体图谱                      │
│  - .md 文章（索引的全局知识）                       │
│  - .entities.json（结构化实体 + 关系）              │
├─────────────────────────────────────────────────────┤
│  Raw Sources (raw/)                                │
│  原始文档，只增不改                                │
├─────────────────────────────────────────────────────┤
│  Working Memory (memory/)                          │
│  最近观察、session 总结、待处理信息                 │
└─────────────────────────────────────────────────────┘
```

### 目录结构

```
llm-wiki/
├── raw/                        # 原始资料（只增不改）
│   ├── github/
│   ├── wechat/
│   └── <topic>/
├── wiki/                       # 编译后的知识库
│   ├── <topic>/
│   │   └── <article>.md        # 带置信度评分的文章
│   ├── .entities.json          # 知识图谱（实体+关系）
│   ├── index.md                # 全局索引
│   └── log.md                  # 操作日志（只追加）
├── memory/                     # 工作记忆
│   ├── sessions/               # session 总结
│   └── working/                # 当前待处理
└── SKILL.md                   # 本文件（Schema 层）
```

---

## 核心机制（v2 新增）

### 1. 置信度评分（Confidence Scoring）

每个事实都携带置信分，格式：

```markdown
> **Confidence: 0.85** | 来源×2 | 3周前确认 | 无矛盾
```

| 分值 | 含义 |
|------|------|
| 0.9+ | 多源确认，近期验证，无矛盾 |
| 0.7-0.85 | 单源但逻辑自洽，或多源但有时效差 |
| 0.5-0.7 | 单源，或新信息与旧信息矛盾中 |
| <0.5 | 推测/噪音/待验证 |

**评分规则：**
- 新 ingest 的内容起步 0.7
- 每多一个独立来源确认 +0.1（上限 0.95）
- 每 30 天未访问或验证 -0.05
- 发现矛盾时相关claim各 -0.2
- 被新来源更新时，旧claim标记 `superseded`，新claim起步 0.75

### 2. 迭代覆盖（Supersession）

当新信息更新旧断言时：
- 旧断言不删除，标记 `> [!SUPERSEDED]` 并链接到新断言
- 新断言包含旧断言的关键内容引用
- 在 `.entities.json` 中 `supersededBy` 字段连接

```markdown
> [!SUPERSEDED by 2026-04-20#section-name]
> 旧断言内容
```

### 3. 遗忘机制（Forgetting）

- 90天未访问的事实降权到 `archived:` 状态
- 180天未访问彻底降权，只保留标题和 `archived:` 标签
- 架构决策衰减慢（每90天-0.02），Transient bug 衰减快（每30天-0.1）
- 降权不删除，可随时提升回来

### 4. 实体提取（Entity Extraction）

Ingest 时提取结构化实体，存入 `.entities.json`：

```json
{
  "entities": [
    {
      "id": "karpathy-llm-wiki",
      "type": "Concept",
      "name": "LLM Wiki",
      "confidence": 0.92,
      "attributes": {
        "creator": "Andrej Karpathy",
        "firstPublished": "2026-04-04"
      },
      "relationships": [
        {"to": "ragr", "type": "contrastsWith", "confidence": 0.9},
        {"to": "agentmemory", "type": "extendedBy", "confidence": 0.95}
      ]
    }
  ],
  "lastUpdated": "2026-04-20"
}
```

### 5. Consolidation Tiers（四层记忆）

| 层级 | 内容 | 保留时间 |
|------|------|---------|
| Working Memory | 最近观察、session 片段 | 即时 |
| Episodic Memory | session 总结、探索结论 | 30天 |
| Semantic Memory | 跨session确认的事实 | 90天+ |
| Procedural Memory | 工作流、模式、套路 | 永久 |

---

## 操作流（v2）

### Ingest（含 v2 增强）

**Step 1 — Fetch（raw/）**
- 获取源内容，保存为 `raw/<topic>/YYYY-MM-DD-descriptive-slug.md`
- 元数据头：source URL, collected date, published date

**Step 2 — 实体提取**
- LLM 阅读 raw 文件，提取实体和关系
- 更新 `wiki/.entities.json`

**Step 3 — 编译（wiki/）**
- 判断：同主题合并 / 新建页面 / 跨主题
- 写入时**标注置信度**
- 检查是否需要 supersession 旧断言

**Step 4 — 涟漪更新**
- 扫描同topic文章是否有被新来源影响的内容
- 扫描其他topic的交叉引用
- 对受影响的断言调整置信度

**Step 5 — 自动化钩子**
- 更新 `wiki/index.md`
- 追加到 `wiki/log.md`
- 检查是否触发 supersession

### Query（含图查询）

**Step 1 — 混合搜索**
```
BM25（关键词） + 向量语义 + 图遍历（从实体节点沿关系边向外走）
```
优先用图遍历找结构关系，BM25/向量找文本匹配。

**Step 2 — 读相关页面**
- 读 `wiki/index.md` 定位文章
- 读相关页面，优先高置信度内容

**Step 3 — 综合回答**
- 引用来源，标注置信度
- "I'm fairly sure about X (confidence 0.88) but less sure about Y (0.62)"

### Lint（v2 增强）

**自动修复：**
- index 一致性（缺条目/死链接/孤儿页面）
- 损坏的交叉引用
- 无效的 raw 引用

**需审查（报告）：**
- 跨文章事实矛盾 → 触发 supersession
- 置信度低于 0.5 → 标记 `[LOW CONFIDENCE]`
- 90天未访问 → 触发降权
- 孤立实体（无关系）→ 标记 `[ORPHAN]`

---

## 质量标准

| 检查项 | 阈值 |
|--------|------|
| 每条断言有来源引用 | 必须 |
| 每篇新文章标注 Confidence | 必须 |
| 无矛盾跨引用 | 必须 |
| index 与实际内容同步 | 必须 |
| 实体关系有类型 | 推荐 |

---

## Schema 层（AGENTS.md 集成）

v2 SKILL.md 是 wiki 的 Schema。AGENTS.md 中的工作空间规则是更高层的 Schema。

- Wiki Schema 定义：**什么信息以什么形式进入 wiki**
- 工作空间 Schema 定义：**Agent 如何在整个系统中运作**

两者协同：AGENTS.md 是宪法，SKILL.md 是 wiki 子法。

---

## 输出格式

根据查询类型，输出可以是：
- 纯文本（简单问答）
- Markdown 文章（深度解释）
- 对比表格（多源比较）
- 时间线（事件梳理）
- 依赖图（实体关系）
- JSON/CSV（结构化导出）

---

*Last updated: 2026-04-20 | v2 upgrade by 薛沁的 OpenClaw*
