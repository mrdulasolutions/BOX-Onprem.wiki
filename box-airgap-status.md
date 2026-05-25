# box-airgap-status

Report the air-gap trust boundaries for the current session. Read-only. Used at session start for sensitive workflows, as a per-session audit artifact, or when an auditor asks "what's closed vs open in the trust model?"

## Usage

```
/box-airgap-status [--llm=<provider>] [--no-cache]
```

Examples:
- `/box-airgap-status` — full report; asks user once about LLM provider
- `/box-airgap-status --llm=aws-bedrock` — declare LLM upfront
- `/box-airgap-status --no-cache` — re-probe everything

## Reports

### Box data path
From [[box-drive-detect]]: mount path, writable, process running, sync state, account email.

### Disk encryption
Probes via `fdesetup status` on macOS. Reports: `ON via FileVault` / `OFF` / `unknown`.

If FileVault is OFF and your compliance regime requires disk encryption → ⚠ flag.

### LLM provider
The plugin can't directly observe the LLM provider. Approach in order:
1. `--llm=<provider>` flag if passed
2. Session cache (if asked previously this session)
3. Probe agent metadata (env vars like `ANTHROPIC_MODEL`, `AWS_BEDROCK_*`, `AZURE_OPENAI_*`)
4. Ask the user once; cache for the session

Provider options:
- `anthropic-api-with-baa`
- `anthropic-api-no-baa`
- `aws-bedrock`
- `azure-gov-ai-foundry`
- `self-hosted`
- `unknown`

### Trust boundary summary

```
CLOSED:
  Box content read/written by this plugin's skills: local FS only

OUT OF SCOPE for this plugin:
  Box Drive's own sync to Box cloud: handled by Box Drive, attested by Box
  Agent prompts to LLM (may contain memory content): <provider above>
  Other agent tools (audit separately)

USER RESPONSIBILITY:
  Disk encryption: <status>
  Physical device security
  Box Drive vendor trust
  LLM provider compliance posture for your data class
```

### Mismatch flags

If `_box-memory.json.settings.compliance_target` is set AND the LLM provider's posture doesn't cover that regime, the skill flags:

```
⚠ Compliance mismatch:
  Declared target:    fedramp-high
  LLM provider:       anthropic-api-with-baa (covers HIPAA, not FedRAMP High)
  → Switch LLM to azure-gov-ai-foundry or self-hosted, OR
  → Update compliance_target if your scope is narrower than declared
```

See [[Compliance by Deployment]] for the per-regulation × LLM crosswalk and [[Supported LLM Configurations]] for provider details.

## Use as audit artifact

Capture the output as a per-session audit artifact. For regulated workflows:
1. Invoke at session start
2. Save the output (clipboard, log, screenshot)
3. Cite as session-level compliance evidence

## When to use

- Session start for any regulated workflow
- Before a `box-write` of regulated content (preferred: automatic via the writer skills)
- When an auditor asks "what's the trust posture right now?"
- After Box Drive restart (use `--no-cache`)

## Don't

- Don't make outbound network calls to probe LLM provider. Use only locally-observable signals.
- Don't claim a boundary is CLOSED that you can't verify. `unknown` is honest.
- Don't cache LLM declaration across sessions — providers can change.

## See also

- [[box-drive-detect]] — the data-path probe
- [[Compliance by Deployment]] — the deployment-model × regulation matrix
- [[Supported LLM Configurations]] — full LLM provider matrix
- [[Air-Gap Trust Model]] — explicit boundary breakdown
- Source: [`skills/box-airgap-status/SKILL.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/skills/box-airgap-status/SKILL.md)
