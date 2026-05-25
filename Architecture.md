# Architecture

The air-gap design rationale.

## Why this variant exists

The cloud plugin (`box-memory`) uses Box's MCP at `mcp.box.com` for every operation — file write, search, AI calls. That works fine for general agent-memory use cases. But for regulated workflows (HIPAA, FedRAMP, ITAR), the data path matters: every outbound API call from the agent runtime is a potential audit concern.

The on-prem variant **eliminates the outbound network path entirely**. Skills write to the local Box Drive desktop-app mount. Box Drive (a Box product, in scope for Box's certs) handles sync to Box cloud. The agent runtime never directly touches Box's API.

```
Cloud variant:
  agent ─[Box MCP / OAuth / HTTPS]─► Box API ─► Box cloud

On-prem variant:
  agent ─[local FS write]─► ~/Library/.../Box-Box/ ─[Box Drive sync]─► Box cloud
```

Result: the agent runtime's environment doesn't need its own SOC / FedRAMP / HIPAA cert. The compliance posture comes from Box Drive (which has it) + Box cloud (which has it).

## Why a separate plugin (not hybrid)

The cloud and on-prem variants are **separate repos and separate plugins** by design. Security shouldn't be implied by configuration.

If they were a single plugin with a "mode" flag:
- Users could accidentally trip into the wrong mode
- "Did the agent fall back to network when the local path failed?" becomes an audit question
- The structural guarantee is config-dependent, not code-dependent

With separate plugins:
- The on-prem plugin physically cannot make a network call to Box — there's no MCP code in the zip
- Static analysis (`scripts/ci-check-airgap.sh`) enforces no `mcp__`, no `api.box.com`, no `https://*.box.com/api`, no `fetch(...box)` patterns in any shipped file
- The compliance boundary is code-defended, not config-defended

See [[Security Layers]] for the 5-layer enforcement.

## What's in the plugin

Per skill:
- `box-drive-detect` — probes local mount + Box Drive process
- `box-airgap-status` — reports trust boundaries for the session
- `box-init` — bootstrap workspace (local mkdir)
- `box-write` — write memory file (local FS)
- `box-recall` — read `_index.json` (local FS only; no Box Search)
- `box-companion` — describe a binary (local agent inspection; no Box AI Extract)
- `box-team` — manage team subtree (local mkdir)
- `box-status` — read workspace config + index (local)
- `box-index-rebuild` — walk local FS, rebuild indexes; merge Box Drive `.conflict` files

## What's NOT in the plugin

Deliberately:
- **Box AI** (Ask, Extract, AI Studio, Hubs Q&A) — all server-side; would violate air-gap
- **Box Hubs workspaces** — Hubs Q&A is the point; without AI, no value over folder workspaces
- **Box AI Agents / AI Studio** — Enterprise Advanced AI feature
- **Metadata template instance application** — requires Box API
- **Box Search fallback** — `box-recall` is local-`_index.json`-only
- **Network calls of any kind to Box** — enforced by CI

See [[Compliance by Deployment]] for what you give up by choosing this variant and [[Air-Gap Trust Model]] for the explicit trust-boundary breakdown.

## Workspace shape — compatible with cloud variant

Both variants write the same `_box-memory.json` and `_index.json` files. A workspace created with the on-prem variant can be opened by the cloud variant later (e.g., when you move from a regulated workflow to general use), and vice versa.

This matters because:
- Schema pinning means changes flow cloud-repo first → bump pin in on-prem
- Single source of truth for schemas (`mrdulasolutions/BOX/references/schema.md`)
- Both plugins share `references/schema.md` via the sync mechanism

See [[Schema]] for the data model and `.schema-pin` mechanism.

## Eventual consistency

The on-prem plugin's writes are eventually-consistent with Box cloud. Box Drive's sync schedule determines when other clients see new content:

| Scenario | Latency |
|---|---|
| Local read by the same agent | Instant |
| Another machine reading via Box Drive | Seconds to minutes (Box Drive sync) |
| Cloud variant reading via Box MCP | Seconds to minutes after sync |
| Box's search index reflecting the new file | ~10 minutes (Box's universal search lag) |
| Box AI / Hubs indexing | ~10 minutes warm-up |

Plan for this in workflows that need cross-machine recall.

## Box Drive `.conflict` files

When two clients write the same file concurrently, Box Drive creates `<filename>.conflict-<timestamp>` instead of overwriting. The plugin's `box-index-rebuild` handles `_index.json.conflict-*` files by merging — union of entries, most-recent `updated_at` wins per entry.

For memory files (`.md`), no auto-merge — the conflict surfaces in `box-index-rebuild --check` and the user picks.

## Trust boundary summary

| Component | Air-gap claim closes? | Compliance source |
|---|---|---|
| Agent ↔ local FS | Yes — within plugin scope | User's OS + disk encryption |
| Box Drive → Box cloud | No — Box Drive does this; covered by Box's certs | SOC 2, HIPAA BAA, FedRAMP, IL4, ITAR (per tier) |
| LLM API (agent's prompt to model) | No — separate trust boundary | Your LLM provider's posture |
| Other agent tools that make network calls | No — out of scope | Audit separately |

See [[Air-Gap Trust Model]] for the comprehensive map.

## See also

- [[Compliance by Deployment]] — deployment-tier × regulation matrix
- [[Security Layers]] — 5-layer hygiene model
- [[Air-Gap Trust Model]] — explicit boundary doc
- [[Schema]] — workspace, memory, companion, index format
- Cloud variant: https://github.com/mrdulasolutions/BOX
