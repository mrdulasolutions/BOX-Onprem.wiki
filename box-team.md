# box-team (on-prem variant)

Manage team subtrees in the local workspace. Create, list, inspect, find cross-team conflicts, or remove a team from config.

**Box folder ACLs are configured in Box (web UI or admin) — this skill creates filesystem structure only and cannot set permissions.**

## Usage

```
/box-team <subcommand> [name]
```

Subcommands: `create <name>` · `ls` · `inspect <name>` · `conflicts` · `remove <name>`

## Differences from cloud variant

- **No Box API for ACL management** — that's always a separate Box admin operation. This is more prominently called out here than in the cloud wiki because air-gap users are usually compliance-focused.
- **Folders created locally via `mkdir`** — Box Drive syncs to cloud on its schedule
- **`folder_id` in workspace config records the relative path**, not a Box folder ID — until Box Drive syncs and we read the assigned ID back (out of scope for v0.0.x)

## Create flow

1. Validate name (kebab-case, lowercase, alphanumeric + hyphens)
2. Check `_box-memory.json.teams[]` doesn't already include it
3. `mkdir -p` for: `teams/<name>/memories/`, `teams/<name>/files/`, `teams/<name>/companions/` (if folder layout)
4. Seed `_index.json` in each new memory-holding folder
5. Acquire workspace lock, append to `teams[]` in `_box-memory.json`, release lock
6. **Surface the access-control reminder prominently:**

```
⚠ Access control reminder:
  This skill creates filesystem structure only. To restrict who can read
  this team's content, set Box folder ACLs in the Box web UI or admin
  console — not here.

  Box Drive will sync these folders to Box cloud on its normal schedule.
  Set the ACLs in Box BEFORE writing sensitive content into the team
  folder, to avoid a window where the content is synced but not yet
  ACL-restricted.
```

## Conflicts subcommand

Scans every accessible team's `_index.json`. Reports:
- Same slug in 2+ teams
- Same title in 2+ teams (different slugs)

Doesn't auto-resolve. Surfaces for user decision.

## Remove subcommand

Confirms twice. Only updates `_box-memory.json.teams[]` — **does not delete memory files**. Optionally moves the team folder to `<workspace>/_archive/teams/<name>/` to keep it out of the active view.

## Why folder ACLs matter more in air-gap

In cloud-variant workflows, an agent might call Box API to set ACLs (still not implemented, but technically reachable). On-prem variant **cannot set ACLs by design** — Box admin must do it. This is a feature, not a bug: the access boundary lives in Box (an attested product), not in the agent runtime.

For regulated multi-team workspaces:
1. Use `box-team create <team>` to create the structure
2. Stop. Don't write sensitive content yet.
3. Open Box web UI, set folder ACLs (Box Drive syncs the new folder once it's created)
4. Confirm ACLs are in effect for the team folder
5. Then proceed to write team-scoped content

## See also

- [[Architecture]] — folder-ACL isolation rationale
- [[Compliance by Deployment]] — multi-team patterns for regulated workspaces
- [[Schema]] — workspace config `teams[]`
- Source: [`skills/box-team/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-team/SKILL.md)
