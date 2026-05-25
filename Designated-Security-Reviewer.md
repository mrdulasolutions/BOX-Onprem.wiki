# Designated Security Reviewer

A human-in-the-loop role that audits each release quarterly to confirm the air-gap claim holds. This is **Layer 5** of the [[Security Layers]] supply-chain hygiene model.

> Source: [`references/designated-security-reviewer-template.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/designated-security-reviewer-template.md)

## Why the role exists

CI scans (Layer 2) catch known patterns. A trained human reviewer catches:
- Indirect network calls (a script downloading a file and piping to bash)
- Compliance claims that don't match what the code actually does
- Trust-model drift (a feature whose security implications aren't documented)
- Coordinated supply-chain attacks where pattern signatures haven't been published yet

Automation is necessary; a designated human reviewer is the layer that makes the security claim **trustworthy for regulated environments**.

## Role responsibilities

- **Cadence:** Quarterly review of the latest release (more often for releases touching SKILL.md, scripts, or `.mcp.json`)
- **Output:** Signed review note posted as a GitHub release asset (e.g., `v0.0.X-security-review.txt`)
- **Escalation:** If a release fails review, the DSR opens a public security advisory + recommends action (revoke release, ship patch)
- **Term length:** 1 year, renewable. Rotation encouraged.

## Required skills

- Read SKILL.md as agent instructions (not just code) and reason about what an LLM following them would do
- Familiarity with Claude Code / Cowork plugin format
- Basic shell scripting
- GPG key custody — DSR maintains a signing key whose public part is published in the repo
- Compliance literacy — HIPAA, FedRAMP, ITAR enough to evaluate trust-model claims

## Per-release review checklist

For each release, the DSR runs through:

### Code review
- [ ] Pull the released zip artifact (not repo source — the artifact is what users install)
- [ ] Verify published SHA256 matches downloaded
- [ ] Unzip + run `ci-check-airgap.sh` against extracted — confirm PASS
- [ ] `claude plugin validate .` against extracted — confirm PASS
- [ ] Manually inspect each SKILL.md body for:
  - Hand-crafted / obfuscated network references (URL strings split across lines, base64-encoded URLs, instructions to "fetch from <service>")
  - Instructions directing the LLM to call MCP tools not declared in `.mcp.json`
  - References to `~/.ssh`, `~/.aws`, or other credential paths the plugin has no business reading
- [ ] Confirm `.mcp.json` is `{"mcpServers": {}}`
- [ ] Confirm `.schema-pin` matches a real BOX commit
- [ ] Compare `synced/*.md` against the pin — byte-identical

### Threat model review
- [ ] Read `references/airgap-trust-model.md` — still accurate?
- [ ] Read `references/supported-llm-configs.md` — provider recommendations still hold?
- [ ] `SECURITY.md` accurately describes the 5-layer model?

### Regression scan
- [ ] Diff against previous reviewed release
- [ ] For each changed line in `.md`/`.json`/`.sh`/`.yml`, confirm the change is benign
- [ ] If new skills were added, run full checklist on each

### Sign-off

```
I, _______________ (name), have completed the review above for release
v0.0.X on _______________ (date). To the best of my ability:

- [ ] The plugin's air-gap claim is intact for this release
- [ ] The supply chain has not been tampered with detectably
- [ ] The compliance documentation accurately reflects what the plugin does

Signature (GPG-signed text file, attached as release asset):

  -----BEGIN PGP SIGNATURE-----
  [signature]
  -----END PGP SIGNATURE-----

Public key fingerprint: _______________
```

## Conflicts of interest

A reviewer must NOT also be:
- A primary contributor to the release under review (maintainers can review their own commits but cannot rubber-stamp)
- An employee of an organization with direct business interest in weakening the claim
- A target of any security advisory affecting this plugin

If conflict arises mid-term, recuse; maintainer designates an interim DSR for the affected release.

## Compensation / governance

**For v0.0.1-v0.0.3 (current):** matt@mrdula.solutions is the de facto reviewer. Goal: transition to external DSR by v0.0.5.

**For external DSRs:**
- Compensation: TBD (project may offer modest stipend; for high-stakes deployments, integrator orgs may compensate their own reviewer)
- Selection: open call via repo issue + community input
- Removal: at maintainer discretion for cause, or by self-recusal

This template is a starting point; specifics evolve as the project matures.

## How to volunteer

Open an issue at https://github.com/mrdulasolutions/BOX-Onprem/issues with:
- Your relevant background (compliance, security, agent platforms)
- Confirmation you can keep a GPG key
- Acknowledgment of the conflict-of-interest rules

## See also

- [[Security Layers]] — the broader 5-layer model
- [[Air-Gap Trust Model]] — what the DSR is verifying
- Source template: [`references/designated-security-reviewer-template.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/designated-security-reviewer-template.md)
