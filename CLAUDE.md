# LLM Wiki — Project Planning Document

> This file is the authoritative source of truth for how this wiki operates.
> It is loaded at the start of every session that touches this project.
> Every contributor (human or AI) must follow these guidelines.

---

## 1. Project Overview

**Wiki Name**: LLM Wiki
**Domain**: 个人知识库搭建 — 方法论、最佳实践、工具评测
**Path**: `~/wiki`（环境变量 `WIKI_PATH`）
**Mission**: 构建一个持久化的、互相链接的 markdown 知识库，作为 LLM 的第二层记忆，与 LLM 共享知识而非每次重新灌输。

**核心理念**（来自 Karpathy）：
- RAG 模式的问题：每次查询都要重新发现知识，无积累
- 核心方案：LLM 增量构建和维护持久化的 wiki（interlinked markdown files）
- 工具：Obsidian（IDE侧）+ LLM Agent（编程侧）+ Git（版本控制）

---

## 2. Three-Layer Architecture

```
Layer 1: raw/        — 原始来源，未经加工的摄取内容
Layer 2: wiki/       — LLM 生成的概念页面，结构化、互相链接
Layer 3: SCHEMA.md   — 约定与规范，wiki 的"宪法"
```

**流向**：Sources → Ingest → Raw Article → Analyze → Wiki Concept Page → Interlink

---

## 3. Directory Structure

```
~/wiki/
├── CLAUDE.md          ← 本文件，项目规划总览
├── SCHEMA.md          ← 领域定义、Tag taxonomy、审核级别
├── index.md           ← 概念页目录（auto-updated）
├── log.md             ← 操作时序记录（只可追加）
├── _archive/          ← 已归档/废弃的概念页
├── concepts/          ← Wiki 概念页（核心内容）
│   ├── illusion-of-clarity.md
│   ├── generation-effect.md
│   └── ...
├── entities/          ← 具体实体（人物/工具/公司）
├── comparisons/       ← 工具/方法对比分析
├── queries/           ← 用户查询及 wiki 响应记录
├── raw/               ← 原始来源（不修改）
│   ├── articles/      ← 博客/文章原文
│   ├── papers/        ← 学术论文
│   ├── transcripts/   ← 视频/播客转录
│   └── assets/        ← 图片/图表等非文本资源
└── handoffs/          ← 跨 session 的任务状态文件（session 相关，非 wiki 内容）
```

---

## 4. Core Operations

### 4.1 Ingest（摄取）

**触发条件**：
- RSS 自动发现新文章（blogwatcher 每日扫描 → cron job 自动触发）
- 用户发送带 `【LLM WIKI Sources】` 标签的内容
- 手动调研（用户要求）

**Process**：
1. 读取原始来源（raw/article 或用户输入）
2. 提取核心知识片段（概念、定义、方法、案例）
3. 判断相关性：是否属于「个人知识库」领域？
4. 筛选质量：最经典、最有实践价值
5. 生成/更新概念页（create or update）
6. 建立双向链接
7. 更新 `index.md`（新页面添加）
8. 追加 `log.md`
9. **Git 提交并推送到远程仓库**（仅当有变更时自动执行）

**Ingest 输出标准**：
```
concepts/[slug].md
├── 概念名称 + 定义（一句话）
├── 核心原理（2-3 句）
├── 实践应用（具体方法）
├── 相关概念（[[link]] 格式，至少 2 个）
├── 来源引用（URL + 日期）
└── Tags: [tag1, tag2]
```

### 4.2 Query（查询）

**触发条件**：用户询问与 wiki 知识相关的问题

**Process**：
1. 在 `concepts/` 中全文搜索相关概念
2. 在 `queries/` 中查找历史查询记录
3. 综合 wiki 知识 + 当前上下文回答
4. 如有必要，更新/补充现有概念页
5. 将查询和回答记录到 `queries/` 便于日后检索

### 4.3 Lint（检查）

**触发条件**：手动或定期检查 wiki 一致性

**检查项**：
- 断链检测（指向不存在的文件）
- 孤立页面（从未被链接的页面）
- Tag 一致性（是否符合 SCHEMA.md taxonomy）
- 内容质量（定义是否清晰、链接是否有效）

---

## 5. Content Standards

### 5.1 收录标准

**领域相关**（满足其一）：
- 个人知识管理（PKM）方法论：Zettelkasten、卡片盒、渐进式写作等
- 认知科学：记忆、注意力、决策、学习
- 工具实践：Obsidian、Logseq、RemNote 等工具的最佳实践
- 思维模型：批判性思维、系统思维、概率思维

**拒绝标准**：
- 与领域无关的泛泛文章
- 低质量/标题党内容
- 纯文学、纯哲学（The Marginalian 的大部分内容）
- 具体新闻、时事

### 5.2 Review Levels（审核级别）

| 级别 | 说明 | 适用内容 |
|------|------|---------|
| **A** | 直接摄入，无需确认 | RSS 扫描中明显高质量、符合领域的经典内容 |
| **B** | 主动推送用户审核 | 不确定是否相关、有争议的来源、新领域首次尝试 |
| **C** | 广泛搜集，用户主导 | 用户主动提供的来源，用户全权判断 |

当前默认：**B 级**

### 5.3 命名规范

**概念页文件名**：
- 格式：`lowercase-kebab-case.md`
- 示例：`illusion-of-clarity.md`、`gut-decision-matrix.md`
- 不使用中文文件名

**概念标题**：
- 在文件内可用中文标题（如 `# 知识幻觉 / Illusion of Clarity`）
- 文件名保持英文 slug

**Wiki Links**：
- 格式：`[[concept-slug]]` 或 `[[concept-slug|显示文本]]`
- Obsidian 标准格式

### 5.4 Tag Taxonomy（官方标签）

```
#learning      — 学习方法论
#memory        — 记忆与遗忘
#attention     — 注意力管理
#decision      — 决策与判断
#thinking      — 思维模型
#tool          — 工具实践
#concept       — 核心概念
#methodology   — 方法论
#cognitive     — 认知科学
#review        — 定期回顾
```

---

## 6. Session Management

**Context 切换阈值**：65% 使用率触发警告，70% 建议切换

**Handoff 流程**：
1. Session 结束时自动写入 `~/.hermes/sessions/{sid}_handoff.md`
2. 新 Session 读取 handoff + `~/.hermes/memories/MEMORY.md`
3. Wiki 内容（`~/wiki/`）始终文件系统级可用，无需 handoff

**Handoff 文件包含**：
- 当前进行中的任务
- 待处理的用户请求
- Wiki 状态快照
- 关键决策记录

---

## 7. Tool Usage

### 7.1 Blogwatcher（RSS 扫描）

```bash
# 扫描所有配置的 RSS 源
~/bin/blogwatcher-cli scan

# 查看队列中的文章
~/bin/blogwatcher-cli list

# 获取文章全文
~/bin/blogwatcher-cli fetch <url>
```

**RSS 源管理**：仅保留 3 个高质量博客：
- Ness Labs（nesslabs.com）
- The Marginalian（themarginalian.org）
- Art of Manliness（artofmanliness.com）— 实用技能类，PKM 相关性低

### 7.2 Wiki 编辑器

首选 Obsidian。VS Code 可作为备选（Markdown 预览插件）。

### 7.3 版本控制

Wiki 内容已纳入 Git 版本控制，远程仓库：`git@github.com:xiuyu0000/llm-wiki.git`

```bash
cd ~/wiki
git add -A
git commit -m "ingest: $(date +%Y-%m-%d) — description"
git push origin main
```

Cron job 会在每日摄入完成后自动执行上述流程（仅在有变更时）。

---

## 8. Quality Rules

1. **每个概念页至少 2 个双向链接** — 孤立页面是 wiki 衰败的标志
2. **来源必须可验证** — 每一页需包含原始 URL 和摄取日期
3. **定义优先于描述** — 每页第一段必须给出概念的一句话说清楚
4. **实践应用必须有** — 空谈概念，无实践 = 垃圾
5. **不修改 raw/ 内容** — 原始来源只读，加工在 concepts/ 完成
6. **Log 只可追加** — `log.md` 的历史记录不可删除或编辑

---

## 9. 当前状态

```
Wiki 规模
├── 概念页：10 个
├── Raw 源：10 篇
├── RSS 追踪：40 篇
└── 审核级别：B（默认）

已摄入的概念
├── illusion-of-clarity    # 知识幻觉
├── generation-effect       # 生成效应
├── tiny-experiments        # 小实验法
├── compensatory-control    # 补偿性控制
├── omnipotence-dilemma     # 全能困境
├── gut-decision-matrix     # 直觉决策矩阵
├── devotion-friction-matrix # 专注摩擦矩阵
├── somatic-regulation      # 身体调节
├── alhazens-method         # Alhazen 批判性思维
└── predictive-mind         # 预测心智

待摄入（用户指定）
├── 费曼学习法
├── 见感思行方法论
└── Graphify 最佳实践
```

---

## 10. Workflow Summary

```
用户发送内容 / RSS 发现新文章
    ↓
Ingest: 判断相关性 + 质量筛选
    ↓
审查级别 A → 直接摄入
审查级别 B → 推送用户审核
审查级别 C → 用户主导
    ↓
生成/更新概念页 → 建立链接 → 更新 index.md → 追加 log.md
    ↓
下一个查询来临时 → Query 操作 → 综合 wiki + 上下文回答
```

---

*Last updated: 2026-04-24*
*Maintained by: Hermes Agent (Curitis Judy project)*
