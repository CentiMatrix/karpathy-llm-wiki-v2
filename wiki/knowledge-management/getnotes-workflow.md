---
Updated: 2026-04-20
Sources: 及时春雨 WeChat (2026-04-19)
Raw: ../../raw/wechat/2026-04-19-getnotes-obsidian-mcp.md
Confidence: 0.72
---

# Get笔记知识流方案

> **Confidence: 0.72** | 来源：个人经验分享，非系统性研究，部分信息待验证

## 一句话

用 MCP + Skill 双轨，让 AI 在手机随手记录和深度加工之间无缝衔接。

## 三段式工作流

```
手机 Get笔记 → 捕获（链接/录音/直播订阅/AI摘要）
         ↓
   get-to-obsidian 插件同步
         ↓
电脑 Obsidian → 深度加工（双向链接/Dataview/Canvas）
         ↓
AI 对话中 → 随口"记一下"，自动存入 Get笔记
```

> **Confidence: 0.75** | 流程逻辑自洽，工具链实际效果待验证

## AI 集成两层方案

| 层级 | 方案 | 特点 | Confidence |
|------|------|------|------------|
| MCP | `getnote-mcp`（github.com/iswalle/getnote-mcp） | 20+操作，Claude Code 直接读写 | 0.70 |
| Skill | `clawhub install getnote` | 轻量，OpenClaw 生态专用 | 0.72 |

## 对我们的价值

### ✅ 可用

- **Get笔记 Skill** — 直接安装：`clawhub install getnote`
  - 支持：链接保存、图片OCR、语义搜索、知识库管理
  - > **Confidence: 0.70** | Skill 存在但未测试

- **MCP + Skill 双轨制** — 思路可借鉴
  - 厚重 MCP（能力全） + 轻量 Skill（触发式）
  - 映射到我们：MCP 做基础设施，Skill 做任务触发层

### ❌ 不适用

- Obsidian 集成（我们不用 Obsidian）
- get-to-obsidian 插件

## 与我们工作流的对比

| 维度 | Get笔记方案 | 我们（OpenClaw） |
|------|------------|-----------------|
| 手机捕获 | Get笔记 App | 飞书 IM |
| 知识库 | Obsidian | `llm-wiki/` |
| AI 集成 | MCP + Skill | 直接集成在 Agent |
| 同步机制 | 插件同步 | 共享 workspace |

> **Confidence: 0.78** | 对比分析为推断

## See Also

- [LLM Wiki Pattern](ai-methods/llm-wiki-pattern.md) — 知识库构建理念对比
- [Claude Code Best Practice](../tools/claude-code-best-practice.md) — Skill 分类体系参考
