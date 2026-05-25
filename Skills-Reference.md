# Skills Reference

9 skills, all FS-only. Each invokable as `/<skill-name>`; each auto-fires from its description.

## Quick reference

| Skill | Slash | Purpose |
|---|---|---|
| [[box-drive-detect]] | `/box-drive-detect` | Probe Box Drive mount + writability + process |
| [[box-airgap-status]] | `/box-airgap-status` | Report trust boundaries for the session |
| [[box-init]] | `/box-init` | Bootstrap a workspace on local Box Drive |
| [[box-write]] | `/box-write` | Save a memory file locally |
| [[box-recall]] | `/box-recall` | Find memories via local `_index.json` |
| [[box-companion]] | `/box-companion` | Describe a binary (no Box AI; local inspection only) |
| [[box-team]] | `/box-team` | Manage team subtrees (local mkdir) |
| [[box-status]] | `/box-status` | Read workspace state from local config + index |
| [[box-index-rebuild]] | `/box-index-rebuild` | Rebuild indexes; merge `.conflict` files |

## Skill categories

### Setup & verification
- [[box-drive-detect]] — confirm Box Drive is ready
- [[box-airgap-status]] — confirm trust posture
- [[box-init]] — bootstrap workspace

### Memory CRUD (the everyday workflow)
- [[box-write]] — save
- [[box-recall]] — find
- [[box-companion]] — describe a binary

### Team / multi-tenant
- [[box-team]] — manage team subtrees

### Maintenance
- [[box-status]] — read-only snapshot
- [[box-index-rebuild]] — recover from drift; resolve `.conflict`

## What's deliberately not here

Compared to the cloud variant ([cloud wiki Skills Reference](https://github.com/mrdulasolutions/BOX/wiki/Skills-Reference)):
- No [[box-tier-detect]] — replaced by `box-drive-detect` (probes Box Drive, not Box API)
- No [[box-mcp-check]] — no MCP at all to check
- No `box-ai-recall`, `box-ai-extract`, `box-ai-agent` — Box AI is incompatible with air-gap

See [[Air-Gap Trust Model]] for what's traded off.

## SKILL.md format

Same as the cloud variant — self-contained markdown with YAML frontmatter, body H1 with slash form, `## What to do` step-by-step.

**Difference**: all SKILL.md files are scanned in CI for forbidden patterns (`mcp__`, `api.box.com`, `https://*.box.com/api`, `raw.githubusercontent.com`, `fetch(...box)`, `curl ...box.com`). The build fails if any appear in a shipped plugin file. This is [[Security Layers]] Layer 2.

## See also

- [[Quick Start]] — minimum-useful sequence
- [[Schema]] — what the skills read and write
- [[Operational Notes]] — Box-side quirks (inherited from cloud)
- [[Architecture]] — why this set of 9 skills
