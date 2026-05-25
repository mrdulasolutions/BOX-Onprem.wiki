# box-index-rebuild (on-prem variant)

Rebuild a folder's `_index.json` (or the workspace-root rollup) by walking the local Box Drive filesystem and re-reading every memory's frontmatter. Also resolves Box Drive `.conflict` files and detects stale companions.

## Usage

```
/box-index-rebuild [<relative-folder-path>] [--check] [--companions-only] [--team=<name>]
```

Examples:
- `/box-index-rebuild` — rebuild every per-folder index + rollup
- `/box-index-rebuild memories/` — single folder
- `/box-index-rebuild --check` — diagnostic, don't write
- `/box-index-rebuild --companions-only` — only check companion freshness

## What it does (on-prem-specific)

1. List local FS (no Box API)
2. Parse YAML frontmatter from every `*.md` in the folder
3. Build inverted maps (`by_id`, `by_slug`, `by_wikilink`, etc.)
4. Detect collisions and frontmatter errors
5. **Companion staleness** — re-compute SHA256 of binaries on local FS, compare to companion's stored hash
6. **`.conflict` file handling** — Box Drive creates `<file>.conflict-<timestamp>` when two clients write the same file. The skill merges `_index.json.conflict-*` files by union of entries + most-recent `updated_at` wins. Deletes the conflict files after successful merge.
7. **Stale lockfile detection** — if `_box-memory.lock` is >30 s old, force-remove (it's stuck)
8. Acquire workspace lock, write new `_index.json` atomically, release lock
9. Rebuild rollup at workspace root
10. Report

## What it detects (specific to on-prem)

- **Stale companions** — companion SHA differs from binary's current
- **Orphan companions** — binary missing from local FS (might be: Box Drive un-syncing, or true delete; report separately)
- **`.conflict` files merged** — count + which files
- **Stale lockfile removed** — yes/no
- Plus the standard: frontmatter parse failures, ID collisions, slug collisions

## Box Drive sync interaction

Box Drive may show `<file>.conflict-<timestamp>` files for `_index.json` if two clients wrote it concurrently:

- Client A writes from on-prem variant → `_index.json` updated locally
- Client B writes from cloud variant on another machine → `_index.json` updated in cloud
- Box Drive syncs → conflict detected → `_index.json.conflict-<timestamp>` appears on client A's machine
- `box-index-rebuild` sees the conflict file, merges, cleans up

For memory `.md` files, no auto-merge — surface as "conflict — user to reconcile" in the report.

## Check mode

`--check` does the scan without writing. Reports drift between current `_index.json` and what a rebuild WOULD produce:

- Entries in current but missing in source (deleted files)
- Entries in source but missing in current (added files)
- Frontmatter mismatch (modified files)

Use before a full rebuild to assess impact.

## Performance

- Each file is a local read. 200 memories → ~200 reads. Fast.
- Larger workspaces (1000+ memories) batch by folder.
- Rollup-only is much cheaper than full rebuild.

## When to use

- After bulk Box Drive sync (e.g., user opened the workspace from a different machine)
- When recall returns stale results
- Periodically (weekly cron via your automation)
- When `.conflict` files appear in the workspace

## See also

- [[Schema]] — index structure + lockfile protocol
- [[Operational Notes]] — drift causes
- Source: [`skills/box-index-rebuild/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-index-rebuild/SKILL.md)
