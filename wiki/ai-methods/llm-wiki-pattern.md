---
Updated: 2026-04-20
Sources: Karpathy (2026-04-04); LLM Wiki v2 (2026-04-13)
Raw: ../../raw/2026-04-19-karpathy-llm-wiki.md
Confidence: 0.92
---

# LLM Wiki Pattern（知识库范式）

> **Confidence: 0.92** | 来源×2 | 验证日期2026-04-20 | 无矛盾
> *本篇文章为 薛沁的 OpenClaw 基于 Karpathy 原版 + v2 gist 综合整理，融合了我们工作空间的实践经验。*

## 一句话

用 LLM 作为"编译器"，把原始资料编译成结构化、可交叉引用的 Wiki——知识只编译一次，之后持续复用，不用每次查询都重新检索。

## 核心思想

### 旧范式：RAG

大多数人的 LLM + 文档使用：
- 上传文件 → LLM 检索相关片段 → 生成回答
- 每次都从零发现知识，没有积累
- 问一个需要综合 5 个文档的细微问题，LLM 必须每次都找出来拼凑

### 新范式：LLM Wiki

不是只在查询时检索，LLM **增量构建和维护持久化 wiki**：
- 添加新资料时，LLM 读取 → 提取关键信息 → **整合到现有 wiki**
- 更新实体页面、修订主题摘要、标注矛盾、交叉引用
- 知识编译一次，持续保持最新，不用每次查询都重新派生

> **Confidence: 0.90** | 直接来自 Karpathy 原文核心论点 | 高可信
> 关键差异：wiki 是**持久的、复合的产物**。交叉引用已在、矛盾已标注、综合理解已反映所有已读内容。

## 三层架构（v1）

| 层级 | 内容 | 维护者 |
|------|------|--------|
| Raw Sources | 原始文档（论文/文章/图片/数据），不可变 | 人类（只增不改）|
| Wiki | LLM 生成的 Markdown：摘要页/实体页/概念页/对比页 | LLM（全权维护）|
| Schema | 规范文档（CLAUDE.md/AGENTS.md），定义结构和约定 | 人类+LLM 共演化 |

> **Confidence: 0.88** | 来自 Karpathy 原文 | v2 扩展为四层

## v2 四层架构

| 层级 | 内容 | 说明 |
|------|------|------|
| Schema | CLAUDE.md / SKILL.md | 定义实体类型、关系、ingest规则 |
| Wiki Layer | wiki/ + .entities.json | 文章 + 知识图谱 |
| Raw Sources | raw/ | 只增不改 |
| Working Memory | memory/sessions/ | 最近观察、session总结 |

> **Confidence: 0.85** | 来源：LLM Wiki v2 gist（2026-04-13）

## 操作流

### Ingest（摄入）

新资料 → LLM 处理 → 更新/创建 wiki 页面 → 更新 index → 追加 log
- 单一资料可能涉及 **10-15 个 wiki 页面**
- 推荐逐条摄入，保持参与

> **Confidence: 0.90** | 直接来自 Karpathy

### Query（查询）

问 wiki 问题 → LLM 读 index → 读相关页面 → 综合回答（带引用）
- 好答案可以**归档回 wiki** 作为新页面（探索结果也复合积累）

### Lint（检查）

定期让 LLM 健康检查：
- 页面间事实矛盾
- 被新资料取代的不新鲜声明
- 孤立页面（无入站链接）
- 被提及但缺乏独立页面的概念
- 缺失的交叉引用

> **Confidence: 0.88** | v2 增强了自动化检查项

## 两个特殊文件

| 文件 | 作用 | 格式 |
|------|------|------|
| `index.md` | 内容目录，按类别组织 | 每页一行：链接+摘要+日期 |
| `log.md` | 时间线，追加记录 | `## [YYYY-MM-DD] ingest \| 标题` |

## v2 新增机制

### 置信度评分

> **Confidence: 0.85** | 来源：LLM Wiki v2 gist

每个事实带置信分：
- **0.9+**：多源确认，近期验证，无矛盾
- **0.7-0.85**：单源但逻辑自洽
- **0.5-0.7**：单源或新旧矛盾中
- **<0.5**：推测/待验证

### 知识图谱

> **Confidence: 0.82** | 来源：LLM Wiki v2 gist

从扁平页面升级为带类型关系的知识图谱：
- 实体：人/项目/库/概念
- 关系：`uses`、`depends on`、`contradicts`、`supersedes`

### 遗忘机制

> **Confidence: 0.80** | 来源：LLM Wiki v2 gist

- 90天未访问 → 降权到 `archived:`
- 180天未访问 → 彻底降权（保留标题）
- 架构决策衰减慢，Bug 衰减快

## 为什么比 RAG 更好

| | RAG | LLM Wiki |
|--|-----|---------|
| 知识积累 | 无，每次从零 | 有，编译一次持续复用 |
| 交叉引用 | 无 | 有，LLM 自动维护 |
| 矛盾处理 | 无 | 有，标注并交叉链接 |
| 维护成本 | 低（只索引） | 低（LLM 承担簿记）|

> **Confidence: 0.90** | Karpathy 原话 + v2 验证

## 我们的位置

**当前状态：** LLM Wiki v2 体系已建立在 `/home/gem/workspace/agent/workspace/llm-wiki/`

**v2 升级（2026-04-20）完成项：**
- ✅ SKILL.md 升级为 v2
- ✅ 现有文章加入置信度评分
- ✅ 建立 `.entities.json` 知识图谱层
- ✅ 四层架构落地

## See Also

- [Karpathy 原 gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)
- [LLM Wiki v2 gist](https://gist.github.com/2233admin/1d07aca568286675f7a4daa17e5fb234)
- [Astro-Han karpathy-llm-wiki SKILL](https://github.com/Astro-Han/karpathy-llm-wiki)
