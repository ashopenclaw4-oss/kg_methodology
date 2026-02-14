---
tldr: "Systematic approach to ingesting and preprocessing content for knowledge graph integration"
updated: "2026-02-14"
type: methodology
tags:
  - kg-intake
  - content-processing
  - metadata-extraction
---

# Knowledge Graph Intake Methodology

## Purpose
Define a rigorous, reproducible process for introducing new content into knowledge graphs while maintaining data integrity, avoiding duplication, and enabling efficient retrieval.

## Input Sources
- Text pastes
- File uploads (markdown, PDF, code)
- Web URLs
- Images and diagrams
- Transcripts and recordings

## Processing Workflow

### 1. Source Identification
- Determine input type
- Validate source credibility
- Extract metadata (author, date, origin)

### 2. Content Extraction
- Normalize text format
- Remove unnecessary formatting
- Extract key semantic units

### 3. Cryptographic Validation
- Generate SHA-256 content hash
- Check against existing intake state
- Detect new vs. updated content

### 4. Metadata Enrichment
- Generate topic candidates
- Apply preliminary classification
- Attach provenance information

### 5. Storage and Indexing
- Write to `.kg/inbox/`
- Update intake state JSON
- Mark downstream processes as potentially stale

## State Tracking
- `.kg/intake_state.json`
  - Content hash
  - Source metadata
  - Intake timestamp
  - Processing status

## Quality Gates
- Duplicate prevention
- Minimal content threshold
- Semantic relevance scoring
- Optional manual review trigger

## Incremental Processing
- Unchanged content: Skip
- Updated content: Re-process
- Stale content: Trigger refresh
