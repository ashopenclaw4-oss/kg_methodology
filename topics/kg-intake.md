---
tldr: "Skill: Accept new content into a vault's inbox — classify, hash, detect changes, prepare for indexing"
updated: "2026-02-09"
type: skill
status: ready
---

# Skill: kg-intake

## Trigger
- User: "Add this to the {vault} knowledge graph"
- User: Pastes content, shares URL, or drops file
- Auto: New file detected in vault's inbox directory

## Prerequisites
- Vault directory exists
- `.kg/` directory exists (create if not)

## Inputs
| Input | Format | Example |
|-------|--------|---------|
| Text | Raw paste or message | Transcript, notes, ideas |
| File | Path to markdown, PDF, code | `/path/to/file.py` |
| URL | Web page or Git repo | `https://github.com/...` |
| Image | Path to screenshot/diagram | `/path/to/diagram.png` |

## Process

1. **Receive** input and determine source type
2. **Extract** raw text:
   - Text: use as-is
   - File: read contents
   - URL: `web_fetch` → markdown
   - Image: vision model → description
3. **Hash**: SHA-256 of extracted content
4. **Check** `.kg/intake_state.json`:
   - Hash matches existing → SKIP
   - Hash differs → mark "updated"
   - New → mark "new"
5. **Write** `.kg/inbox/{source_id}.md` with frontmatter
6. **Update** `.kg/intake_state.json`

## Outputs
- `.kg/inbox/{source_id}.md` per new/updated item
- Updated `.kg/intake_state.json`

## Incremental
- Unchanged content (same hash): skipped entirely
- Updated content: re-ingested, downstream marked stale

## Execution
```
# Ash runs this directly via exec/read/write tools
# No external dependencies needed
```
