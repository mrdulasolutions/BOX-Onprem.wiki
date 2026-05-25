# Air-Gap Trust Model

The plugin closes the **Box data path** between agent and Box. It does NOT close every trust boundary in your agent runtime. This page documents the exact boundaries.

> Full reference at [`references/airgap-trust-model.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/airgap-trust-model.md).

## In scope (boundaries this plugin closes)

| Component | Source of compliance |
|---|---|
| Agent reads/writes at `~/Library/CloudStorage/Box-Box/...` | Your OS, disk encryption, FS perms |
| Workspace metadata (`_box-memory.json`, `_index.json`) | Local FS |
| Memory files and companions | Local FS |

Once a file is written to the local mount, the plugin's job is done.

## Handled by Box (not this plugin)

| Component | Box compliance |
|---|---|
| Box Drive sync engine → Box cloud | SOC 2 (all tiers), HIPAA BAA (Enterprise), FedRAMP Moderate (Enterprise), FedRAMP High (Enterprise Plus), DoD IL4 (Enterprise Plus / Government), ITAR (Enterprise Plus / Government) |
| Box cloud at-rest | Same Box attestations |
| Box folder ACLs and sharing | Box's RBAC; managed in Box admin |

## Out of scope (your responsibility)

| Concern | What to do |
|---|---|
| **LLM API calls** | Agent prompt to LLM may contain memory content; that leaves the device. See [[Supported LLM Configurations]]. |
| **Local disk encryption** | Enable FileVault (macOS) / BitLocker (Windows). Verify with `/box-airgap-status`. |
| **Other agent tools** | The plugin's claim is scoped to its 9 skills. Audit other plugins / tools separately. |
| **Box folder sharing** | If user shares folder externally, plugin can't constrain recipient. Manage in Box admin. |
| **Box Drive itself** | Third-party binary; user trusts Box as vendor. Covered by existing Box vendor relationship. |
| **Agent runtime compromise** | Host OS compromise = all bets off. Standard endpoint security. |
| **LLM provider compromise** | Separate trust boundary; choose providers with relevant attestations. |

## Box AI features are deliberately not reachable

The cloud variant ([`mrdulasolutions/BOX`](https://github.com/mrdulasolutions/BOX)) integrates:
- `box-ai-recall` (`/2.0/ai/ask`)
- `box-ai-extract` (`/2.0/ai/extract_structured`)
- `box-ai-agent` (Box AI Studio)
- Hubs Q&A workspaces

**None of those are available in this plugin.** Box AI is entirely server-side. Calling any of them would violate the air-gap claim.

Trade-offs of choosing on-prem:

| Capability | Cloud variant | On-prem |
|---|---|---|
| OCR for PDFs / TIFF / PNG / JPEG | Yes — Box AI Extract | No — companion notes the format wasn't parseable |
| Semantic Q&A across memory | Yes — `box-ai-recall` | No — exact lookup only |
| Hub Q&A across 20k files | Yes (Enterprise Plus) | No — folder-only |
| AI Studio agents | Yes (Enterprise Advanced) | No |

## Air-gap-compatible alternatives

For each Box AI feature, a local substitute that preserves the air-gap:

| Box AI feature | Air-gapped alternative |
|---|---|
| Semantic Q&A | Self-hosted LLM (Ollama, llama.cpp) reading memory files from local mount |
| PDF/image OCR | Local OCR tool (`tesseract`, `ocrmypdf`); agent saves output as a memory |
| Hub-indexed Q&A | A local vector DB you maintain yourself (Chroma, LanceDB) — out of plugin scope |
| AI Studio locked agents | Your agent platform's own system prompts and guardrails |

All keep the data path local and the air-gap intact. Cost: Box's product polish, but compliance preserved.

## Verify the claim

1. Run `/box-airgap-status` — enumerates closed/open boundaries in current environment
2. Inspect the released plugin zip; confirm SHA256 matches published value
3. Run `scripts/ci-check-airgap.sh` against the extracted zip — should report no forbidden patterns
4. Monitor outbound traffic during skill invocation (Little Snitch on macOS) — should see zero traffic to `*.box.com` from the agent

## When the claim breaks

- A SKILL.md is modified post-install to add network calls (CI catches this for releases; post-install user trust)
- The agent runtime is compromised (out of plugin scope)
- Box Drive is compromised (out of plugin scope; Box vendor risk)
- LLM provider is breached (separate trust boundary)
- User adds Box MCP tools to their session alongside this plugin — the MCP would still work and would still call Box

Last point matters: if you co-install the cloud variant (`box-memory:box-init` etc.) on a regulated workspace, the cloud plugin's skills can make Box API calls. Plugin namespace disambiguates which one fires — but discipline is required.

## See also

- [[Compliance by Deployment]] — deployment-tier × regulation
- [[Supported LLM Configurations]] — closing the LLM trust boundary
- [[Security Layers]] — supply-chain hygiene
- Full reference: [`references/airgap-trust-model.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/airgap-trust-model.md)
