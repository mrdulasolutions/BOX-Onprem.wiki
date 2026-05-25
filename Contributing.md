# Contributing

How to propose changes to `box-memory-onprem`. The air-gap claim is structural, so contributions go through tighter gates than a normal repo — every PR must pass CI's airgap scan and schema-sync check before review.

## What we accept

- **Bug fixes** for the 9 shipped skills
- **New on-prem-friendly skills** that don't violate the air-gap envelope (FS-only, no MCP, no Box API calls)
- **Compliance documentation** updates (new regulation, updated Box Trust Center URL, etc.)
- **Platform support** (Windows, Linux variants)
- **Performance** improvements that keep the air-gap envelope intact
- **Audit / security review** contributions (see [[Designated Security Reviewer]])

## What we do not accept

Anything that violates the air-gap claim:

- Box API calls (`api.box.com`, `mcp.box.com`, etc.)
- Outbound network requests of any kind during skill execution
- MCP server declarations beyond the empty `.mcp.json`
- Imports of `@anthropic-ai/box-mcp` or similar cloud-only packages
- Calls to remote LLM services from within skill code (LLM use is the agent runtime's responsibility, not the plugin's)

These are enforced by `scripts/ci-check-airgap.sh`. PRs that introduce forbidden patterns will fail CI.

## Where things live

```
BOX-Onprem/
├── .claude-plugin/plugin.json    # plugin manifest
├── .mcp.json                     # declares zero MCP servers (do not change)
├── .schema-pin                   # SHA of cloud repo we pin to
├── skills/<name>/SKILL.md        # 9 skills
├── references/                   # on-prem-only docs
│   ├── airgap-trust-model.md
│   ├── compliance-by-deployment.md
│   ├── supported-llm-configs.md
│   ├── box-drive-paths.json
│   └── designated-security-reviewer-template.md
├── synced/                       # fetched from cloud repo (DO NOT EDIT)
│   ├── schema.md
│   ├── tier-matrix.md
│   ├── architecture.md
│   └── operational-notes.md
├── scripts/
│   ├── build.sh
│   ├── sync-shared-refs.sh
│   ├── ci-check-airgap.sh
│   └── ci-check-schema-sync.sh
├── .github/workflows/ci.yml
├── .git-hooks/pre-commit
├── SECURITY.md
└── CHANGELOG.md
```

## Setup

```bash
git clone https://github.com/mrdulasolutions/BOX-Onprem.git
cd BOX-Onprem
git config core.hooksPath .git-hooks  # enable pre-commit airgap scan
```

The pre-commit hook scans staged files for forbidden patterns before allowing the commit. This catches mistakes locally before they hit CI.

## Proposing a change

1. **Fork and branch.** Branch name format: `fix/<short-desc>`, `feat/<short-desc>`, `docs/<short-desc>`, `security/<short-desc>`.

2. **Make the change.** Keep PRs focused — one logical change per PR.

3. **Run local checks:**
   ```bash
   bash scripts/ci-check-airgap.sh
   bash scripts/ci-check-schema-sync.sh
   claude plugin validate .
   bash scripts/build.sh
   ```
   All four must pass.

4. **Update `CHANGELOG.md`.** Add an `### Unreleased` section with your change. Maintainers will move it under a release header at tag time.

5. **Update wiki if applicable.** If you change a skill's behavior, update its wiki page. If you add a skill, add a wiki page using the existing pattern.

6. **Open the PR.** Include in the description:
   - What changed and why
   - Whether the change touches the air-gap envelope (almost always "no")
   - Whether the change touches `synced/` (if yes, this is wrong — see below)
   - CI output of the four local checks above

## Special case: touching `synced/`

The `synced/` directory is **fetched** from the cloud repo at the SHA in `.schema-pin`. Direct edits to files in `synced/` are always wrong — CI will fail with a schema-sync mismatch.

If you need to change something in `synced/`:

1. Open a PR on the cloud repo (`mrdulasolutions/BOX`) with the change.
2. Wait for it to merge and get a commit SHA.
3. In this repo, run `bash scripts/sync-shared-refs.sh <new-sha>` to update `.schema-pin` and re-pull.
4. Commit the updated `.schema-pin` and `synced/` together.

Never edit `synced/` files in isolation.

## Special case: adding a new skill

New skills must:

1. **Be FS-only.** No network, no MCP, no Box API.
2. **Have a SKILL.md** with YAML frontmatter (name, description, when-to-use) and a `## What to do` body.
3. **Use the slash-form H1** in the body — e.g., `# /my-new-skill`.
4. **Pass `ci-check-airgap.sh`** — no forbidden patterns.
5. **Have a wiki page** at `BOX-Onprem.wiki/<skill-name>.md` linked from [[Skills Reference]].
6. **Update [[Architecture]]** if the skill changes the data model.

If the skill needs anything outside the air-gap envelope, it does not belong in this repo. Propose it to the cloud variant instead.

## Special case: documenting a new on-prem quirk

If you discover a Box Drive / filesystem quirk we don't document:

1. Add it to [[Operational Notes]] (this wiki) following the same shape as existing notes: Symptom / Cause / Workaround / Implementation impact / Severity.
2. If there's a user-visible symptom, also add a flow to [[Troubleshooting]].
3. If the plugin can work around it programmatically, file a separate issue or PR for the workaround.

## Special case: compliance updates

The compliance landscape changes — Box adds certifications, regulators publish new guidance, deployment models shift. To update:

1. Verify all URLs in [[Compliance by Deployment]] are live.
2. If Box has added a new cert (e.g., IL5 once authorized), update the table.
3. If a regulation has changed materially (e.g., HIPAA Safe Harbor revisions), update the relevant column.
4. Cite the source — Box official page, federal register entry, or auditor guidance.

Run `bash scripts/ci-check-airgap.sh` even on docs-only changes — accidentally pasting an API endpoint into a doc would fail.

## Security issues

**Do not file public issues for security problems.** Use the private security advisory flow:
https://github.com/mrdulasolutions/BOX-Onprem/security/advisories/new

See `SECURITY.md` for response SLAs and PGP key. The designated security reviewer (see [[Designated Security Reviewer]]) responds within 48 hours for critical issues.

## Release process

Maintainers tag releases as `v0.x.y`. Each release:

1. Aggregates all `### Unreleased` changelog entries under a new version header
2. Runs the full build via `scripts/build.sh`
3. Computes SHA256 of `dist/box-memory-onprem-vX.Y.Z.zip` and publishes in release notes
4. Attaches `dist/audit-log.json` and `dist/ci-check-airgap.log` as release assets
5. Pushes the release tag

See [[Security Layers]] Layer 3 for the SHA256 publishing requirement.

## Code of conduct

Be respectful. Disagreements happen — keep them about the code, not the contributor. Security concerns trump aesthetic concerns. If a change is fundamentally unsafe (violates the air-gap claim), maintainers will close the PR with explanation; the architecture is non-negotiable.

## Getting help

- Questions about how to contribute: open a discussion at https://github.com/mrdulasolutions/BOX-Onprem/discussions
- Questions about specific quirks: read [[Operational Notes]] and [[Troubleshooting]] first
- Questions about compliance: read [[Compliance by Deployment]]
- Security questions: PRIVATE advisory, not public issue

## See also

- [[Architecture]] — why the constraints exist
- [[Security Layers]] — the five enforcement layers
- [[Designated Security Reviewer]] — the quarterly review process
- [[Air-Gap Trust Model]] — what the plugin guarantees vs what it doesn't
- Repo: https://github.com/mrdulasolutions/BOX-Onprem
- Cloud variant Contributing: [BOX Contributing](https://github.com/mrdulasolutions/BOX/wiki/Contributing)
