# Supported LLM Configurations

The plugin closes the Box data path. The LLM API call is a **separate trust boundary** that depends on your model provider. Below are configurations and what each buys you.

> Full reference at [`references/supported-llm-configs.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/supported-llm-configs.md).

## Configuration matrix

| LLM setup | Trust posture | Typical use case |
|---|---|---|
| **Anthropic API + signed BAA** | HIPAA-eligible (if BAA covers your use case) | Healthcare workflows. Prompts (including memory content) leave the device to Anthropic; data is covered under BAA. |
| **AWS Bedrock with Claude** | Inherits AWS compliance (HIPAA, FedRAMP Moderate, ITAR per region) | Federal / commercial workloads. Bedrock runs Claude inside AWS's attestation boundary. |
| **Azure Government AI Foundry** (Claude or compatible) | Azure Gov attestations (FedRAMP High, DoD IL4/IL5, ITAR) | DoD/IC workloads requiring high-side accreditation. |
| **Self-hosted / local models** (Ollama, llama.cpp, NIM, vLLM) | Closest to true air-gap — model on same device or LAN | True air-gap workflows. Trade-off: typically smaller/weaker than frontier offerings. |

## Recommendations by regulatory regime

| Framework | Recommended LLM |
|---|---|
| **HIPAA** | Anthropic API + BAA, OR AWS Bedrock with HIPAA-eligible services declared |
| **FedRAMP Moderate** | AWS Bedrock (FedRAMP Moderate authorized) or self-hosted on approved infra |
| **FedRAMP High** | Azure Government AI Foundry (FedRAMP High) or self-hosted on approved infra |
| **DoD IL4 / IL5** | Azure Government AI Foundry (IL4/IL5 tenants) or self-hosted in IL-aware deployment |
| **ITAR** | Azure Government or self-hosted on US-persons-only infrastructure |
| **Strictest air-gap** | Self-hosted model on the same device — zero network egress |

## What the plugin requires (regardless of LLM)

Nothing platform-specific. The plugin runs in any agent runtime that supports the Skill format. Whatever you choose for the LLM provider, the plugin's Box data path stays local-FS-only.

## Per-provider setup notes

### Anthropic API + BAA

1. Confirm active BAA with Anthropic for your use case (contact Anthropic sales / legal)
2. Configure agent to call Anthropic API directly (not through a proxy without the BAA)
3. Document the BAA in your compliance file — auditors will ask

### AWS Bedrock

1. Run in an AWS region with the relevant attestation (FedRAMP Moderate: most commercial; FedRAMP High: GovCloud)
2. Use HIPAA-eligible Bedrock invocations if HIPAA matters
3. Configure VPC endpoints to keep traffic inside AWS

### Azure Gov AI Foundry

1. Deploy in Azure Government tenant (Gov Cloud, not commercial)
2. AI Foundry deployment in FedRAMP High / IL5 region
3. Azure Private Link for traffic to stay off public internet

### Self-hosted

1. Model server on the same device or LAN with no internet egress
2. Agent's LLM endpoint config points at `localhost` or private IP
3. Block outbound LLM calls at host firewall as belt-and-suspenders
4. Accept the model-quality trade-off — smaller open-weight models are typically less capable

## When the plugin's claim is broken (LLM side)

- LLM provider breach — separate concern, mitigations above
- LLM provider sub-processes prompts through a vendor with weaker compliance — review DPA
- You send memory content to an LLM whose posture doesn't cover your data class — config error; see crosswalk in [[Compliance by Deployment]]

## Verify via `/box-airgap-status`

The skill reports the LLM provider currently in use (where the agent runtime exposes it) and flags mismatches with your declared `compliance_target`.

Use at session start for sensitive workflows. Capture the output as audit evidence.

## See also

- [[Compliance by Deployment]] — regulation × LLM crosswalk
- [[Air-Gap Trust Model]] — broader boundary breakdown
- [[box-airgap-status]] — the verification skill
- Full reference: [`references/supported-llm-configs.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/supported-llm-configs.md)
