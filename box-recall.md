# box-recall (on-prem variant)

Find memories by ID, wikilink, slug, structured filter, or free text. **Reads only from local `_index.json` files** — no Box Search, no Metadata Query, no Box AI.

## Usage

```
/box-recall <query> [--kind=<kind>] [--tag=<tag>] [--team=<team>] [--limit=<n>] [--include-superseded]
```

Examples:
- `/box-recall auth strategy` — free text
- `/box-recall [[Login Flow]]` — wikilink lookup
- `/box-recall --kind=decision --tag=security` — structured filter
- `/box-recall --id=mem_01HXYZ...` — exact memory ID

## Differences from cloud variant

- **No Box Search fallback** — no API
- **No Metadata Query** — no API
- **No `box-ai-recall` fallback** — Box AI not reachable; the cloud variant suggests AI fallback when local sparse, but on-prem can't
- **Local FS reads only** — fast and deterministic regardless of Box account status

## Multi-strategy ranking (local-only)

| Path | When |
|---|---|
| Direct ID fetch | Query is `mem_<ulid>` |
| Wikilink lookup | Query matches `[[Title]]` in `by_wikilink` |
| Slug lookup | Query matches `by_slug` |
| Structured filter | `--kind`, `--tag`, `--team`, `--status` set |
| Free-text title/slug/tag match | Free-text query scanned across `entries[]` |
| Body content fallback | <50 memories total + nothing else matched |

## When local recall isn't enough

For semantic / fuzzy / cross-language Q&A, the on-prem variant has no built-in option. Workarounds:

- **Self-hosted LLM** reads memory files from Box Drive mount and answers — no Box API involved, air-gap intact. See [[Supported LLM Configurations]] for guidance.
- **Switch workflow to the cloud variant** for this query, then return to on-prem for write.

## Don't

- Don't call any Box API
- Don't fabricate matches — dangling wikilink is a real dangling reference
- Don't return superseded memories silently — always note when surfacing them

## See also

- [[Schema]] — index structure
- [[box-index-rebuild]] — if recall returns stale data
- [[Supported LLM Configurations]] — for self-hosted semantic recall alternatives
- Source: [`skills/box-recall/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-recall/SKILL.md)
