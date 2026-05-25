# Changelog

All notable changes to `box-memory-onprem`. Mirrors `CHANGELOG.md` in the repo — that file is the source of truth.

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); semver per [SemVer 2.0](https://semver.org/spec/v2.0.0.html).

## [0.0.3] — 2026-05-24

### Added

- **`references/compliance-by-deployment.md`** — a deployment-tier compliance posture document scraped from Box's Trust Center. Maps the three deployment models (A: on-prem air-gapped / B: hybrid on-prem+cloud / C: cloud only) against every regulatory regime Box publicly claims coverage for (HIPAA, FedRAMP Moderate, FedRAMP High, DoD IL4, ITAR, EAR, GxP, FINRA, GDPR, etc.).

  For each regulation:
  - Recommended deployment model
  - Required Box plan tier (Business / Enterprise / Enterprise Plus / Enterprise Advanced / Box for Federal)
  - Required Box add-ons (Box Governance, KeySafe, Zones, Shield)
  - Authoritative public Box URLs to cite

  Plus the caveats Box doesn't always emphasize: shared-responsibility boundary, the BAA tier gate, GovCloud-vs-commercial separation, certs Box does NOT claim, and Box Drive's not-publicly-enumerated scope.

  Workspace config gains opt-in declaration fields under `settings`:
  - `compliance_target: hipaa | fedramp-moderate | fedramp-high | il4 | itar | gxp | gdpr | null`
  - `box_plan: business | enterprise | enterprise-plus | enterprise-advanced | box-federal`
  - `box_addons: [governance, keysafe, zones, shield]`
  - `box_zone: us | gov | eu-ireland | eu-germany | uk | au | jp | sg`
  - `baa_signed: <date or null>`

  These let [[box-airgap-status]] flag mismatches (e.g., declared HIPAA target but plan = Business → fail).

### Why this is in the on-prem repo specifically

Regulated workloads are the primary reason users choose the air-gapped variant over the cloud variant. They need to defend their deployment choice to auditors. This doc gives them the citations.

### Verification

- All Box-official URLs verified live (May 2026)
- Caveats from Box's own pages cited explicitly
- `claude plugin validate` — PASSES
- `ci-check-airgap.sh` — PASSES
- `ci-check-schema-sync.sh` — PASSES (`.schema-pin` unchanged from v0.0.2)

### Disclaimer

Box's compliance landscape changes. The doc is dated; re-verify links and renew attestation requests at least annually. Auditors care about cert vintage — request current attestation reports from your Box CSM each year.

## [0.0.2] — 2026-05-24

### Changed — docs sync with BOX v0.1.0

The cloud variant shipped v0.1.0 with extensive Box AI integration (Box AI Ask, Extract Structured, AI Studio agents, Hubs Q&A, official MCP at `mcp.box.com`). This on-prem release documents the deliberate boundary between the two variants — Box AI is server-side and cannot be reached from an air-gapped plugin by construction.

- **`.schema-pin` bumped to `mrdulasolutions/BOX@7403fb0bd4fd2803f247f8637510d2556fa457e5`** (the v0.1.0 release commit). Picks up the new Notes 7 (Hub indexing warm-up) and 8 (SDK v10.6.0 `tags` breaking change) in `synced/operational-notes.md`.
- **`references/airgap-trust-model.md`** — new section "Box AI features are deliberately not reachable from this plugin" explicitly documents what the cloud variant offers, the trade-offs of choosing on-prem, and air-gap-compatible alternatives for each Box AI capability (self-hosted LLM, local OCR, local vector DB).

### Why no code changes

The air-gap claim is structural — no Box API calls, no MCP server, no outbound URLs during skill execution. Adding Box AI features would violate that by design. This release is a docs-only sync to keep the on-prem variant aligned with the cloud variant's narrative without compromising the security boundary.

### When to install both variants

If your workflow has both air-gapped portions (regulated data) and online portions (general work), install both plugins. They have separate plugin namespaces (`box-memory:` vs `box-memory-onprem:`) and don't conflict. Pick the appropriate variant per workflow.

### Verification

- `claude plugin validate .` — PASSES
- `scripts/ci-check-airgap.sh` — PASSES
- `scripts/ci-check-schema-sync.sh` — PASSES (synced refs match `.schema-pin`)

## [0.0.1] — 2026-05-24

### Initial release

The on-prem / air-gapped variant of [`mrdulasolutions/BOX`](https://github.com/mrdulasolutions/BOX). Same agent-memory model, restricted to local filesystem operations on the Box Drive desktop-app mount. Skills make zero outbound calls to Box during execution; Box Drive handles compliant sync to Box cloud separately.

**9 skills** (each is also a `/box-*` slash command):

| Skill | Purpose |
|---|---|
| [[box-drive-detect]] | Probe Box Drive mount + writability + sync state |
| [[box-airgap-status]] | Report trust boundaries for the current session |
| [[box-init]] | Bootstrap a workspace on the local Box Drive folder |
| [[box-write]] | Save a memory file locally (lockfile-protected) |
| [[box-recall]] | Find memories via local `_index.json` |
| [[box-companion]] | Generate companion `.md` for a local binary file |
| [[box-team]] | Create local team subtrees |
| [[box-status]] | Read workspace state from local config + index |
| [[box-index-rebuild]] | Rebuild indexes from local FS scan; resolve `.conflict` files |

**Supply-chain hygiene** — five enforcement layers documented in `SECURITY.md`:

1. Local pre-commit hook (`.git-hooks/pre-commit`) — scans staged files for forbidden network patterns
2. GitHub Actions CI (`.github/workflows/ci.yml`) — runs airgap + schema-sync gates on every PR
3. Release artifact SHA256 published in release notes
4. Per-release audit log + airgap scan output as release assets
5. Quarterly designated security reviewer (template at `references/designated-security-reviewer-template.md`)

See [[Security Layers]] for detail.

**Schema sync** — pinned to `mrdulasolutions/BOX@180f27268b08318988334dcc2219321f20e24989`. Shared docs (schema, tier-matrix, architecture, operational-notes) are fetched into `synced/` via `scripts/sync-shared-refs.sh`. CI verifies no drift via `scripts/ci-check-schema-sync.sh`.

**Platform support** — macOS only in v0.0.1. Windows support planned for v0.0.4.

## Roadmap

| Target | Version | Notes |
|---|---|---|
| Windows support | v0.0.4 | Box Drive paths + sync semantics differ on Windows; needs probe + validation |
| Linux experimental | v0.1.0 | Unofficial Box Drive ports exist; will document caveat + best-effort support |
| FIPS 140-3 module pairing | v0.1.0 | Validate against FIPS-mode crypto libraries for FedRAMP High |
| Audit-log signing | v0.2.0 | Cryptographically sign audit log entries with workspace key |

See https://github.com/mrdulasolutions/BOX-Onprem/issues for in-flight work.

## See also

- Source of truth: [`CHANGELOG.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/CHANGELOG.md) in the repo
- [[Contributing]] — how to propose changes
- [[Security Layers]] — the five hygiene layers
- Cloud variant changelog: [BOX Changelog](https://github.com/mrdulasolutions/BOX/wiki/Changelog)
