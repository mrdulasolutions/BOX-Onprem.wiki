# Compliance by Deployment

Maps **what compliance posture you can claim** based on how you deploy the plugin(s) against your Box account. Every claim cites a Box-official source so auditors can verify.

> Full reference at [`references/compliance-by-deployment.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/compliance-by-deployment.md). This is the wiki summary.

## Three deployment models

- **Model A — On-prem air-gapped**: only `box-memory-onprem` (this plugin). Skills make zero outbound calls to Box. Box Drive handles all sync.
- **Model B — Hybrid**: both `box-memory-onprem` and [`box-memory`](https://github.com/mrdulasolutions/BOX) installed. User picks per workflow.
- **Model C — Cloud only**: just `box-memory` (no on-prem). Full Box AI + Hubs + AI Studio access.

## TL;DR — Which model for which regulation

| Regulation | Recommended | Required Box plan | Notes |
|---|---|---|---|
| **HIPAA** | Any | Enterprise+ (BAA-eligible) | Sign BAA with Box |
| **GDPR / UK DP** | Any | All plans | Choose Box Zones region |
| **PCI DSS** | Any | All plans | Box is Level 1 certified |
| **FedRAMP Moderate** | A or B (A is cleaner) | Box for Federal | GovCloud tenant |
| **FedRAMP High** | A or B | Box for Federal | GovCloud; covers Box AI |
| **DoD IL4 (CUI)** | A (B if cloud workflows can scope to non-CUI) | Box for Federal | GovCloud |
| **DoD IL5** | **Not currently claimable via Box** | — | Verify with Box sales |
| **ITAR** | A (B with strict scoping) | Box for Federal | GovCloud + US-persons |
| **EAR** | A or B | Box for Federal | GovCloud |
| **IRS 1075** | A or B | Box for Federal | GovCloud |
| **CJIS** | A or B | Box for Federal | GovCloud |
| **StateRAMP** | A or B | Box for Federal | GovCloud |
| **FINRA / SEC 17a-4** | B or C | Enterprise+ + Box Governance | Retention add-on |
| **GxP / 21 CFR Part 11** | B or C | Box GxP offering | Add-on |
| **GLBA** | Any | Enterprise+ | Standard Box DPA |

Air-gap reminder: Model A's air-gap claim is about the **box-memory data path**. Your LLM provider is a separate trust boundary — see [[Supported LLM Configurations]].

## Authoritative Box URLs

Cite these to auditors:

| Topic | URL |
|---|---|
| Box Trust Center | https://www.box.com/trust |
| Security & compliance | https://www.box.com/security-compliance |
| FedRAMP (Moderate + High) | https://www.box.com/fedramp |
| Government / Federal | https://www.box.com/government |
| Box AI FedRAMP High | https://www.box.com/industries/government-federal |
| HIPAA support FAQ | https://support.box.com/hc/en-us/articles/360044194833 |
| GxP offering | https://www.box.com/gxp |
| Box Zones | https://www.box.com/zones |
| FedRAMP achievement press release | https://www.boxinvestorrelations.com/news-and-media/news/press-release-details/2025/Box-Achieves-FedRAMP-High-Authorization/default.aspx |
| Box for Federal endpoints (dev) | https://developer.box.com/guides/security/fedramp |

NDA-gated (request from Box CSM):
- SOC 1/2/3 reports
- ISO 27001 certificate
- FedRAMP package (SSP/SAR/POA&M)

## Caveats Box doesn't always emphasize

### BAA tier gate

You **cannot** sign a HIPAA BAA on Free / Personal / Personal Pro / Starter / Business / Business Plus. Storing PHI on those plans = out of compliance. Upgrade to Enterprise+ first.

### GovCloud is separate

Commercial Box tenants do **not** inherit FedRAMP / IL4 / ITAR from Box's enterprise certs. You must be on **Box for Federal**.

### Certs Box does NOT publicly claim

- DoD IL5
- ISO 27701, 27036
- C5 (Germany), ENS (Spain), IRAP (Australia)
- FedRAMP+ MDA

If your regulator requires these, verify with Box sales — don't assume.

### Shared-responsibility

Box's certs cover **Box's controls**. Configuration matters: external sharing settings, retention policies, KeySafe key management, folder ACLs, user roles. Misconfigured = out of compliance.

### Renewal

SOC, ISO, FedRAMP all require ongoing renewal. Request current attestations annually from your CSM.

## Workspace declaration

`_box-memory.json.settings` supports declaring compliance:

```yaml
settings:
  compliance_target: hipaa | fedramp-moderate | fedramp-high | il4 | itar | gxp | gdpr | null
  box_plan: business | enterprise | enterprise-plus | enterprise-advanced | box-federal
  box_addons:
    - governance
    - keysafe
    - zones
    - shield
  box_zone: us-east | us-west | gov | eu-ireland | eu-germany | uk | au-sydney | jp-tokyo | sg-singapore
  baa_signed: <date or null>
```

[[box-airgap-status]] reads these and flags mismatches.

## How to use this with an auditor

1. Pick deployment model
2. Confirm Box plan + add-ons
3. Cite the Box-official URLs from the matrix
4. Document `compliance_target` in workspace config
5. Run `/box-airgap-status` for per-session audit evidence

## See also

- [[Air-Gap Trust Model]] — explicit trust-boundary breakdown
- [[Supported LLM Configurations]] — LLM-side compliance posture
- Full reference: [`references/compliance-by-deployment.md`](https://github.com/mrdulasolutions/BOX-Onprem/blob/main/references/compliance-by-deployment.md)
