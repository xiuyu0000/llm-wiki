# Wiki Schema

## Domain
个人知识库的搭建与管理 — 方法论（费曼学习法、见感思行、金字塔原理等）+ 最佳实践（Graphify、Obsidian、PKM 系统设计）+ 工具评测

## Conventions
- File names: 小写英文，词间用连字符（如 `zettelkasten-method.md`、`second-brain-tools.md`）
- 每个 wiki 页面以 YAML frontmatter 开头（见下方模板）
- 使用 `[[wikilinks]]` 关联其他页面，每个页面至少 2 个外部链接
- 更新页面时必须更新 `updated` 日期
- 新页面必须添加到 `index.md` 对应 section
- 所有操作必须追加到 `log.md`
- **来源标注规则：** 综合 3+ 来源的页面，在相关段落后附加 `^[raw/articles/source-file.md]`
- **审核级别：** B（中等）— 主动推送给用户审核的变更需附变更说明

## Frontmatter
```yaml
---
title: Page Title
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | query | summary
tags: [from taxonomy below]
sources: [raw/articles/source-name.md]
confidence: high | medium | low        # 默认为 medium
contested: true                        # 当存在未解决矛盾时设置
contradictions: [other-page-slug]      # 与之矛盾的其他页面
review: pending | approved | rejected  # B级审核状态
---
```

## Tag Taxonomy
[ Define top-level tags before using them. ]

- 方法论：zettelkasten, para, cornell, feynman-technique,见感思行, 卡片盒, 写作流程
- 工具：obsidian, roam-research, logseq, notion, 他荐工具, 自荐工具
- 概念：spaced-repetition, memory-palace, mental-models, 知识图谱, 双向链接
- 最佳实践：graphify, second-brain, note-taking, knowledge-management, 生产力
- 评估维度：学习效果, 持久度, 提取速度, 维护成本, 入门门槛
- Meta：对比, 时间线, 争议, 预测, 资源

## Page Thresholds
- **创建页面：** 实体/概念在 2+ 来源中出现，或在一个来源中处于核心位置
- **合并到现有页面：** 来源提及的内容已被现有页面覆盖
- **不创建页面：** 一次性提及、微末细节、或超出领域范围的内容
- **拆分页面：** 超过 200 行时拆分为子主题并互相链接
- **归档页面：** 内容完全被取代时移动到 `_archive/`

## Entity Pages
- 概述 / 是什么
- 关键事实与日期
- 与其他实体的关系（使用 `[[wikilinks]]`）
- 来源引用

## Concept Pages
- 定义 / 解释
- 当前认知状态
- 开放问题或争议
- 相关概念（使用 `[[wikilinks]]`）

## Comparison Pages
- 比较的对象与原因
- 比较维度（推荐表格格式）
- 结论或综合判断
- 来源

## Update Policy
当新信息与现有内容矛盾时：
1. 比较日期 — 通常较新的来源取代较旧来源
2. 确实存在矛盾时，两种立场并存并注明日期和来源
3. 在 frontmatter 中标记：`contradictions: [page-name]`
4. 在 lint 报告中标记待用户审查
