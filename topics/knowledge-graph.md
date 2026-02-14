---
tldr: "Interconnected nodes of knowledge in Obsidian enabling agent traversal and human exploration"
updated: "2026-02-08"
type: topic-rollup
vaults: [kg_methodology_rough_draft, kg_development_research]
total_pages: 50
---

# Knowledge Graph (Cross-Vault Rollup)

This topic appears in 2 professional vaults with ~50 total pages.

## Per-Vault Summary

### KG Methodology Rough Draft
**TLDR**: Interconnected nodes of knowledge in Obsidian enabling agent traversal and human exploration
**Pages**: ~42
**Key content**: BFS traversal, progressive disclosure, topic registries, Docker volume export, age-off scoring
**Open**: [Open in vault](obsidian://open?vault=kg_methodology_rough_draft&file=02_refinement_epochs/epoch_4/vault/topics/knowledge-graph)

### KG Development Research
**TLDR**: Research on how to organize, build, and interact with knowledge graphs
**Pages**: 8
**Key content**: Federated vault architecture, YAML frontmatter schema, epoch pipeline design, collaborative workflows
**Open**: [Open in vault](obsidian://open?vault=kg_development_research&file=00_overview)

## Aggregated Insights

- Knowledge graphs serve as **persistent memory** for both humans and agents
- The core navigation pattern is **TLDR-driven BFS**: read summaries, rank relevance, dive deeper
- **Obsidian** is the rendering layer; the data model is Markdown + YAML frontmatter
- **Docker volumes** enable sharing compiled graphs with agents as read-only artifacts
- The **federated architecture** allows multiple specialized graphs to compose into a larger system
- **Log(N) traversal** is the target — achieved through topic partitioning

## Related Standards
- [[../standards/yaml-frontmatter]] — Frontmatter required on all KG pages
- [[../standards/content-atomicity]] — 200-1000 words per page
- [[../standards/topic-normalization]] — Consistent topic naming
