---
source: https://mp.weixin.qq.com/s/4BOXlBr6pFe6Rgafsq5aoA
collected: 2026-04-19
published: Unknown
author: 及时春雨
---

# Get笔记+Obsidian+MCP 知识流水线

## 主题

用 get-to-obsidian 开源插件 + Get笔记开放API（MCP + Skill），搭建「手机随手记，电脑深度用」的知识流水线。

## 核心产品

| 产品 | 定位 |
|------|------|
| Get笔记 | 手机端信息捕获（剪藏/录音/直播订阅/AI摘要） |
| Obsidian | 电脑端知识连接（双向链接/Dataview/Canvas） |
| get-to-obsidian | 两者之间的同步桥梁 |

## AI 集成方案

1. **getnote-mcp** — 让 Claude Code 直接读写 Get笔记（20+操作）
   - 地址：github.com/iswalle/getnote-mcp
2. **Get笔记 Skill** — 给 OpenClaw/ClawHub 生态用的轻量方案
   - 安装：`clawhub install getnote`
   - 地址：raw.githubusercontent.com/iswalle/getnote-openclaw/main/SKILL.md

## 完整工作流

```
手机 Get笔记 → 捕获（链接/录音/直播订阅）
         ↓
   get-to-obsidian 插件同步
         ↓
电脑 Obsidian → 深度加工（双链/Dataview）
         ↓
AI 对话中 → 随口"记一下"，自动存入 Get笔记
```

## 对我们的价值

### ✅ 有用的
1. **Get笔记 Skill 已存在** — OpenClaw 生态可以直接安装 `clawhub install getnote`
2. **MCP + Skill 双轨制思路** — Get笔记作者的两层方案可借鉴
3. **知识流管理理念** — 手机捕获 / 电脑连接 / AI 无感记录三段式

### ❌ 噪音
- 主要个人工作流分享，主观偏好较强
- 我们不用 Obsidian，get-to-obsidian 插件不适用
