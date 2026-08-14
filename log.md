# Wiki Log

> 全部 wiki 操作的时序记录。只可追加，不可编辑。
> 格式：`## [YYYY-MM-DD] action | subject`
> 操作类型：ingest, update, query, lint, create, archive, delete
> 当条目超过 500 条时轮换：重命名为 `log-YYYY.md`，新建空白文件。

## [2026-08-14] ingest | Ingested Polyvagal Theory from RSS scan
- Source:
  - raw/articles/polyvagal-theory-themarginalian-2026-08-05.md
- Concept created:
  - concepts/polyvagal-theory.md
- Backlinks updated:
  - concepts/somatic-regulation.md
  - concepts/predictive-mind.md
  - concepts/gut-decision-matrix.md
- Updated index.md (15 → 16 pages)
- Classification: 26 newly discovered articles (AoM 8 + Marginalian 18 + Ness Labs 0); 1 A-level ingested, 2 B-level flagged for user review, 23 C-level skipped.

## [2026-08-01] ingest | Ingested Abilene Paradox concept from RSS scan
- Source:
  - raw/articles/abilene-paradox-artofmanliness-2026-07-27.md
- Concept created:
  - concepts/abilene-paradox.md
- Updated index.md and established bi-directional wikilinks.
- Classified 7 B-level articles for user review and 14 C-level articles skipped.

## [2026-07-15] ingest | Ingested Easy Discipline concept from RSS feeds
- Source:
  - raw/articles/easy-discipline-artofmanliness-2026-07-14.md
- Concept created:
  - concepts/easy-discipline.md
- Updated index.md and linked these pages bi-directionally as per schema.

## [2026-07-14] ingest | Ingested 3 new core concepts from RSS feeds
- Sources:
  - raw/articles/reading-as-self-discovery-themarginalian-2026-07-06.md
  - raw/articles/productive-constraints-artofmanliness-2026-05-12.md
  - raw/articles/creative-forgetting-themarginalian-2026-05-26.md
- Concepts created:
  - concepts/reading-as-self-discovery.md
  - concepts/productive-constraints.md
  - concepts/creative-forgetting.md
- Updated index.md and linked these pages bi-directionally as per schema.

## [2026-04-24] lint | wiki quality check + wikilink repair
- Tool: ~/.hermes/scripts/wiki_lint.py — broken link detection, orphan page detection, tag validation
- Git init + initial commit: 739072b
- Wikilink format: all converted from display-name to slug format (e.g. [[Illusion of Clarity]] → [[illusion-of-clarity]])
- Orphan pages fixed: predictive-mind, alhazens-method, gut-decision-matrix (all now have incoming links)
- Remaining broken links: 9 wikilinks pointing to concepts not yet ingested (metacognition, experimental-mindset, zettelkasten, processing-fluency, autocomplete-culture, attention) — future ingest debt
- Commit: 427ebd4

## [2026-04-24] ingest | The Marginalian batch (2 sources)
- Sources selected for wiki relevance: Alhazen (critical thinking), Andy Clark (predictive mind)
- Raw files created:
  - raw/articles/alhazen-critical-thinking-marginalian-2026-04-22.md
  - raw/articles/experience-machine-andy-clark-marginalian-2026-04-19.md
- Wiki pages created:
  - concepts/alhazens-method.md
  - concepts/predictive-mind.md
- The Marginalian: 18 articles scanned, 2 selected; rest are literary/philosophical, below relevance threshold for PKM domain

## [2026-04-24] ingest | Ness Labs batch (8 sources)
- Source: https://nesslabs.com — 10 articles ingested, 8 selected for wiki
- Raw files created:
  - raw/articles/illusion-of-clarity-nesslabs-2026-04-08.md
  - raw/articles/gut-decision-matrix-nesslabs-2026-03-11.md
  - raw/articles/tiny-experiments-tedx-nesslabs-2026-01-22.md
  - raw/articles/omnipotence-dilemma-nesslabs-2026-02-19.md
  - raw/articles/somatic-regulation-nesslabs-2026-01-15.md
  - raw/articles/devotion-friction-matrix-nesslabs-2026-01-08.md
  - raw/articles/annual-review-2025-nesslabs-2025-12-18.md
  - raw/articles/tether-featured-tool-nesslabs-2026-02-03.md
- Wiki pages created (concepts/):
  - concepts/illusion-of-clarity.md
  - concepts/generation-effect.md
  - concepts/tiny-experiments.md
  - concepts/compensatory-control.md
  - concepts/omnipotence-dilemma.md
  - concepts/gut-decision-matrix.md
  - concepts/devotion-friction-matrix.md
  - concepts/somatic-regulation.md
- RSS feeds: Ness Labs (10), The Marginalian (20), Art of Manliness (10) — 40 articles tracked

## [2026-04-24] create | Wiki initialized
- Domain: 个人知识库搭建与管理 — 方法论 + 最佳实践 + 工具评测
- Structure: SCHEMA.md, index.md, log.md + raw/{articles,papers,transcripts,assets}, entities/, concepts/, comparisons/, queries/, _archive/
- wiki-path: ~/wiki
- review-level: B (medium — proactive push for user review)
- Initial setup by Hermes Agent for Curitis Judy
