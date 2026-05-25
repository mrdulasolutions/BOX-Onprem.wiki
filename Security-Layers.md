# Security Layers

The air-gap claim is enforced by **what code ships**, not by config. Five layers ensure no outbound Box API call leaks into a released plugin.

> Source: [`SECURITY.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/SECURITY.md)

## Layer 1 — Pre-commit hook (local)

`.git-hooks/pre-commit` greps every staged SKILL.md and shipped file for forbidden patterns:

- `mcp__` (any MCP tool reference)
- `api.box.com`
- `https://*.box.com/api`
- `raw.githubusercontent.com`
- `fetch(...box)`, `curl ...box.com`

Devs install via `git config --local core.hooksPath .git-hooks`.

Local overrides (`--no-verify`) don't propagate — CI re-runs.

## Layer 2 — GitHub Actions CI

`.github/workflows/ci.yml` runs on every PR + push to main:

1. `scripts/ci-check-airgap.sh` against the built plugin zip (same forbidden-pattern scan, applied to extracted contents)
2. `scripts/ci-check-schema-sync.sh` confirms `synced/` matches the pin in `.schema-pin`
3. `claude plugin validate .` against the manifest + every SKILL.md

CI failure blocks merge. Mandatory status check; cannot be bypassed via repo settings.

## Layer 3 — Release SHA256s published

Every release notes publish SHA256 hashes for the plugin zip and skills bundle. Users verify before install:

```bash
shasum -a 256 /tmp/plugin.zip
# Compare to the value in release notes
```

GPG signing of release artifacts is planned for v0.0.5.

## Layer 4 — Audit log per release

Each release page includes:
- A diff summary vs the previous release
- The full output of `ci-check-airgap.sh` against the released zip
- The `.schema-pin` value at release time
- SHA256 of every artifact

This makes "did this release introduce a network call?" answerable without running anything — just read the release notes.

## Layer 5 — Designated Security Reviewer (quarterly)

A human reviewer (template at [[Designated Security Reviewer]]) audits every release. Catches what pattern matching can't:

- Cleverly-obfuscated network references (string concatenation, base64)
- Indirect calls via dependencies / transitive imports
- SKILL.md content that would direct an LLM to make network calls implicitly

Each review is signed and posted as a release asset (e.g., `v0.0.X-security-review.txt`).

The role is intentionally separated from the maintainer — same person should not author plugin code AND sign off on security posture.

## Why five layers and not one

Pattern-matching CI is fast and cheap but bypassable by encoding. A human review is thorough but slow and infrequent. **Both, together, give defense in depth.**

- Layer 1 catches typos before commit
- Layer 2 catches anyone who skipped the hook
- Layer 3 catches "did I download the right zip?"
- Layer 4 makes audits cheap (read the release notes)
- Layer 5 catches the truly creative attacks that automation misses

## How to verify the claim

For each release:

1. Download the plugin zip
2. Compute SHA256 and compare to the release notes value
3. Run `scripts/ci-check-airgap.sh <plugin.zip>` against the downloaded zip locally
4. (Optional) Compare against the previous release's diff summary
5. (Optional) Inspect the signed review note for the release

This is reproducible verification — anyone can run it.

## Reporting vulnerabilities

- Preferred: open a private security advisory on the repo
- Email: matt@mrdula.solutions

We respond to acknowledged reports within 5 business days.

## See also

- [[Designated Security Reviewer]] — Layer 5 role template
- [[Air-Gap Trust Model]] — the claim being enforced
- Source: [`SECURITY.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/SECURITY.md)
