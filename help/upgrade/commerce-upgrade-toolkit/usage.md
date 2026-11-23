---
title: Use the Commerce Upgrade Toolkit
description: Plan upgrade hops, assess compatibility, review reports, execute approved changes, and prepare a deployment runbook with the Commerce Upgrade Toolkit.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---
# Usage and upgrade workflow

After [installation](installation.md), open the Commerce checkout in your coding agent. Run the slash commands in **agent chat**, not in a terminal. The current coding-agent session coordinates the workflow; selecting a custom agent is not required.

Start with `/upgrade-hop` without a version. Review and approve each hop separately rather than treating all commands as a script to run without review.

## Command reference

Replace `<version>` with the next reviewed target release. Do not enter the angle brackets or placeholder literally.

| Command | Purpose |
| --- | --- |
| `/upgrade-hop` | Discover the environment and propose a multi-hop roadmap. No UCT scan is required. |
| `/upgrade-assess <version>` | Produce an optional, read-only HTML and Markdown compatibility assessment using baseline and target UCT scans. |
| `/upgrade-hop <version>` | Analyze compatibility and blockers for the next approved hop. |
| `/upgrade-hop-execute <version>` | Apply separately approved changes for one hop, with validation and safety gates. |
| `/upgrade-deploy-prep` | Check deployment readiness and produce a human-operated runbook. Does not deploy. |

## Upgrade workflow

![Commerce Upgrade Toolkit workflow: plan, review the next target, analyze UCT evidence, approve exact changes, execute and validate one hop, then repeat or prepare human-operated deployment.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **Plan the roadmap.** Run `/upgrade-hop`. Confirm the local or development project and environment. Review the detected current version, proposed target, intermediate hops, and planning risks.
1. **Select the next hop.** Use the next target from the approved roadmap. Resolve unclear targets or environments before analysis.
1. **Analyze compatibility.** Run `/upgrade-hop <version>` and approve the scan scope. The workflow verifies UCT, captures the approved scan, and normalizes supported evidence before generating findings.
1. **Review the pre-hop report.** Resolve missing evidence, quarantine findings, and other execution blockers. Approve the exact changes separately; a roadmap or report does not authorize fixes.
1. **Execute and validate.** Run `/upgrade-hop-execute <version>`. Review backup and environment prerequisites, approve the proposed changes, and validate each chunk and the completed hop.
1. **Repeat for the next hop.** A hop is complete only after its validation passes. Analyze the next planned target before executing it.
1. **Prepare deployment.** Run `/upgrade-deploy-prep` after every planned hop is complete and deferred items are resolved or signed off. Readiness checks must pass before a runbook is produced. A human approves and performs deployment.

>[!WARNING]
>
>Back up the database and `app/etc/env.php`, including the encryption key, before each hop. Keep backups outside public reports and source control. Production deployment, infrastructure changes, and encryption-key operations remain human-controlled.

## Example: plan and analyze an upgrade

In agent chat, begin with:

```text
/upgrade-hop
```

Review the resulting roadmap. Suppose the reviewed roadmap identifies `2.4.8` as the next target. Analyze that hop with:

```text
/upgrade-hop 2.4.8
```

The version is illustrative, not a recommendation for every project. Choose the version supported by your actual current version, environment, dependencies, and reviewed roadmap.

Review the pre-hop report and resolve blockers. Only after approving the exact changes, use:

```text
/upgrade-hop-execute 2.4.8
```

If validation fails, keep the hop incomplete, resolve the failure, and resume through the execution gates. Do not skip ahead to the next hop.

## Example: request a read-only assessment

An assessment is optional and can run before or after planning. It does not replace hop analysis or execution approval.

For a reviewed target such as `2.4.8`, run:

```text
/upgrade-assess 2.4.8
```

A complete assessment requires successful baseline and target UCT captures and supported normalization. Installation or a successful version probe alone is not sufficient.

If UCT evidence is unavailable, choose **manual setup or repair**, **continue incomplete**, or **stop**. An incomplete assessment must show **UCT: Not assessed**, the reason, and required follow-up. Unavailable counts remain unavailable (`null`), not zero. Quarantined findings remain human-review blockers.

## Planning without live discovery

If the local or development environment, source access, or discovery scope is not yet approved or available, request a **Provisional roadmap - execution not authorized** in agent chat. Provide the current Commerce version, edition, and desired target if known. You can mark unresolved inputs as unknown or skip them for now.

The provisional response separates known facts from proposals and lists unknowns, blocked actions, missing evidence or approvals, and next steps. It uses supplied non-secret facts and permitted public documentation. It does not inspect an unreviewed checkout, run project commands, or write project state and reports without the required approvals. Missing version evidence produces an unversioned checklist, not invented upgrade hops.

To continue with live discovery, confirm that the exact local or development instance has no production credentials or access, and approve the displayed routine command and metadata scope. Review the resulting roadmap before hop analysis. Previously supplied facts are evidence, not consent to execute commands.

## Reports and how to use them

| Stage | Output | Review focus |
| --- | --- | --- |
| Planning | Upgrade state and multi-hop roadmap with approved discovery and write scope; otherwise a provisional in-chat roadmap or checklist | Proposed sequence, environment assumptions, and planning risks. Not a compatibility assessment or execution approval. |
| Optional assessment | Read-only HTML and Markdown assessment | Baseline and target evidence, compatibility findings, limitations, and required client input. Not execution approval. |
| Hop analysis | Pre-hop report | Findings, proposed work, decisions, risks, and blockers for one target. |
| Hop execution | Post-hop report and updated progress | Applied changes, validation results, and remaining work. Completion requires passing validation. |
| Deployment preparation | Readiness verdict and deployment runbook | Readiness blockers and human-operated deployment instructions. |

Reports are self-contained local files in your Commerce project. The current agent session runs approved scans and normalization; the documentation agent composes reports. Assessment PDF or DOCX conversion is human-operated.

Report generation does not clear scan, quarantine, validation, or deployment-approval gates. Do not reuse stale reports after a failed capture or publication.

## Prepare deployment

After completing and validating all approved hops, run:

```text
/upgrade-deploy-prep
```

Review readiness blockers and resolve them before proceeding. The resulting runbook supports human-operated deployment; this command does not deploy the application.

## Further guidance

- [Known limitations and considerations](limitations.md)
- [Troubleshooting](troubleshooting.md)
- [Detailed toolkit workflow and evidence-gate diagrams](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
