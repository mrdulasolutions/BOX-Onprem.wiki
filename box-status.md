# box-status (on-prem variant)

Read-only snapshot of the workspace state.

## Usage

```
/box-status [--check-indexes] [--team=<name>] [--no-cache]
```

## Reports

- Workspace name + path (absolute, local)
- Created / updated timestamps
- Backend: `local` (Box Drive)
- Owner app: `box-memory-onprem`
- Plugin version
- Box Drive status (from cached `box-drive-detect` or fresh probe with `--no-cache`)
- Workspace contents — by status, by kind, companion count, binary count
- Per-team stats
- Index health (drift detection, only with `--check-indexes`)
- Most recent memories (top 5)
- Top tags (top 5)
- Settings + compliance declaration

## Compliance evidence

If `_box-memory.json.settings.compliance_target` is set, the skill cross-checks against the LLM provider (from `box-airgap-status` cache) and flags mismatches. See [[Compliance by Deployment]] for the per-regulation × LLM crosswalk.

## Differences from cloud variant

- **No Box AI usage stats** — there are no AI calls to summarize
- **No tier-based capability matrix** — the on-prem variant doesn't probe Box tiers
- **Sync status from Box Drive instead of API quota** — sync queue / offline state surfaced from Box Drive's local indicators

## When to use

- Session start
- Before a heavy operation (`box-index-rebuild`, bulk `box-write`)
- As an audit summary
- When the user asks "what's in my Box Memory workspace?"

## Don't

- Don't modify anything — read-only
- Don't auto-refresh `box-drive-detect` unless `--no-cache` — use the cache
- Don't rebuild indexes during status; surface drift, suggest `/box-index-rebuild`

## See also

- [[box-drive-detect]] — what `box-status` reports for backend
- [[box-airgap-status]] — full trust posture
- [[box-index-rebuild]] — what to run if drift is detected
- Source: [`skills/box-status/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-status/SKILL.md)
