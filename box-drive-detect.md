# box-drive-detect

Probe the local Box Drive desktop-app mount to confirm the air-gapped backend is ready. Cached result lives in workspace config (24 h TTL).

## Usage

```
/box-drive-detect [--refresh]
```

## What it probes

1. **Mount path exists** — walks macOS candidates: `~/Library/CloudStorage/Box-Box/` (modern), `~/Box/` (legacy), `~/Box Sync/` (older). Plus user-declared override path from `_box-memory.json.settings.box_drive_path_override`.
2. **Mount is writable** — touch + delete a probe file at `<mount>/.box-memory-probe`.
3. **Box Drive process running** — `pgrep -i 'Box'` / `ps -ax`. If not running, local writes succeed but sync to Box cloud is deferred.
4. **Account email** — best-effort read from Box Drive's local config (`~/Library/Application Support/Box/Box/`).
5. **Sync state** — `idle` / `pending` / `offline` / `unknown`. Unknown is honest if Box Drive doesn't expose status.

## Hard rule — no fallback

If any check fails, the skill surfaces a clean error pointing at the fix. **Never escalates to a network path** — that would defeat the air-gap claim by construction.

Error messages:
- **No mount found** → "Install Box Drive (https://www.box.com/drive), sign in, and try again."
- **Mount not writable** → "Check Box Drive is running and signed in with write access."
- **Process not running** → "Local writes will succeed but won't sync to Box cloud until Box Drive is started."
- **Account email mismatch** → if user declared an expected account in workspace config, surface the discrepancy.

## Output

Writes to `_box-memory.json.local_backend`:

```json
{
  "backend": "local",
  "drive_path": "/Users/.../Library/CloudStorage/Box-Box",
  "drive_writable": true,
  "drive_process_running": true,
  "drive_account_email": "user@example.com",
  "sync_state": "idle",
  "detected_at": "<ISO>"
}
```

## When to use

- Called automatically by `box-init`, `box-airgap-status`, and most write-path skills
- After Box Drive is restarted (use `--refresh`)
- When troubleshooting "Box Drive not mounted" errors

## See also

- [[Box Drive Setup]] — full installation walkthrough
- [[Box Drive Paths]] — known mount paths per OS / Box Drive version
- [[box-airgap-status]] — broader trust posture report
- Source: [`skills/box-drive-detect/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-drive-detect/SKILL.md)
