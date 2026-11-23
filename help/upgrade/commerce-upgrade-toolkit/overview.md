---
title: Commerce Upgrade Toolkit overview
description: Learn how the Commerce Upgrade Toolkit helps developers plan, assess, and execute approved Adobe Commerce upgrades with GitHub Copilot or Claude Code.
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
# Commerce Upgrade Toolkit

The Commerce Upgrade Toolkit provides AI-guided, developer-approved workflows for upgrading Adobe Commerce on cloud infrastructure (PaaS). Use GitHub Copilot or Claude Code to plan upgrade steps, assess compatibility, review proposed changes, and prepare a deployment runbook.

The toolkit works with an existing local or development Commerce checkout. It supports version upgrades, not extension development for Adobe Commerce as a Cloud Service (SaaS).

>[!IMPORTANT]
>
>Use the toolkit in a local or development environment without production access or credentials. AI-generated plans, reports, and successful scans are not proof of compatibility or production readiness. Review and approve the environment, upgrade plan, and exact changes before execution.

## Who is this guide for?

This guide is intended for developers and integrators who maintain Adobe Commerce on cloud infrastructure and are familiar with Composer, Commerce command-line tools, and their project's development environment.

## What the toolkit provides

| Capability | Description |
| --- | --- |
| Upgrade planning | Discover the current environment and propose a roadmap with intermediate upgrade steps, called *hops*. Planning does not require a UCT scan. |
| Compatibility assessment | Produce a read-only HTML and Markdown assessment from baseline and target Upgrade Compatibility Tool (UCT) evidence. |
| Hop analysis | Analyze the next approved target, classify compatibility findings, and produce a pre-hop report with risks and blockers. |
| Approved execution | Apply separately approved changes for one hop, validate the changes, and record the results. |
| Deployment preparation | Check readiness and produce a human-operated deployment runbook. The toolkit does not deploy. |

## How the toolkit relates to UCT

The [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) analyzes installed modules and core code against a target Commerce version. The Commerce Upgrade Toolkit uses UCT evidence as part of a broader planning, analysis, and validation workflow. It does not replace UCT or install it during toolkit setup.

A complete compatibility assessment requires a working UCT executable, successful required scans, and supported normalization of the captured results. A planning-only roadmap is not a compatibility assessment. See [known limitations](limitations.md#compatibility-evidence).

## Get started

1. Review the prerequisites and [install the toolkit](installation.md) inside your Linux development environment.
1. Open the same Commerce checkout in GitHub Copilot or Claude Code.
1. Run `/upgrade-hop` in agent chat to create a planning-only roadmap.
1. Review the roadmap before analyzing or executing the next hop.

See [usage and upgrade workflow](usage.md) for commands, examples, and a workflow diagram.

If live discovery is not yet approved or available, `/upgrade-hop` can provide a provisional roadmap in chat from known, non-secret inputs. It does not run project commands or write project state without the required approvals. A provisional roadmap is not authorization to execute an upgrade. See [planning without live discovery](usage.md#planning-without-live-discovery).

## Guides in this section

| Guide | Description |
| --- | --- |
| [Installation and setup](installation.md) | Development environment requirements, CLI installation, agent setup, verification, and updates. |
| [Usage and upgrade workflow](usage.md) | Planning, optional assessment, hop analysis, approved execution, reports, and deployment preparation. |
| [Troubleshooting](troubleshooting.md) | Installation, environment, UCT evidence, and interrupted-update recovery. |
| [Known limitations and considerations](limitations.md) | Platform boundaries, incomplete assessments, approvals, data handling, and human-controlled operations. |

## Resources and feedback

- [Commerce Upgrade Toolkit repository](https://github.com/adobe/commerce-upgrade-toolkit)
- [Overview of the Commerce upgrade process](../overview.md)
- [Report a toolkit issue](https://github.com/adobe/commerce-upgrade-toolkit/issues)

Do not include customer code, credentials, personal data, or confidential material in public issues. Report suspected vulnerabilities through [Adobe's security reporting channel](https://helpx.adobe.com/security/alertus.html).
