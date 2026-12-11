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

>[!NOTE]
>
>The Commerce Upgrade Toolkit is currently available in beta. Features, commands, and behavior might change before general availability.

The Commerce Upgrade Toolkit provides AI-guided, developer-approved workflows for upgrading Adobe Commerce on cloud infrastructure (PaaS). Use GitHub Copilot or Claude Code to assess compatibility, plan upgrade steps, review proposed changes, and prepare a deployment runbook.

The Commerce Upgrade Toolkit uses the [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) (UCT) to assess your project, then guides you through planning and applying the upgrade.

The toolkit works with an existing local or development Commerce checkout. It supports version upgrades, not extension development for Adobe Commerce as a Cloud Service (SaaS).

>[!NOTE]
>
>Before you start an upgrade, back up your local database and the `app/etc/env.php` file. Use the toolkit in a local or development environment without production access or credentials. AI-generated plans, reports, and successful scans are not proof of compatibility or production readiness. Review and approve the environment, upgrade plan, and exact changes before execution.

## Who is this guide for?

This guide is intended for developers and integrators who maintain Adobe Commerce on cloud infrastructure and are familiar with Composer, Commerce command-line tools, and their project's development environment.

## What the toolkit provides

| Capability | Description |
| --- | --- |
| Compatibility assessment | The first phase of `/upgrade-hop`. Produces a read-only HTML assessment of core, services, PHP, third-party extension, and patch compatibility, with High, Medium, or Small complexity ratings. |
| Upgrade planning | Turns the assessment into an ordered, dependency-aware task list and an upgrade roadmap. Planning authorizes nothing. |
| Hop analysis | Gathers Upgrade Compatibility Tool (UCT) findings for the target, classifies them, and produces a pre-hop report with risks and blockers. |
| Approved execution | Applies separately approved changes one task at a time with `/upgrade-hop-execute`, validates the changes, and records the results. |
| Deployment preparation | The final phase of `/upgrade-hop-execute`. Checks readiness and produces a human-operated deployment runbook. The toolkit does not deploy. |
| Status and help | `/upgrade-help` shows where your upgrade stands, the exact next command, and answers how-to questions. It is read-only. |
| Service-requirement upgrades | `/upgrade-hop --require mariadb=10.6` finds the lowest release that meets a service requirement. |
| Security gate | Scans AI-generated code changes before they are applied and requires typed human approval for sensitive changes. |

## How the toolkit relates to UCT

The [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md)  (UCT) analyzes installed modules and core code against a target Commerce version. The Commerce Upgrade Toolkit uses UCT evidence as part of a broader assessment, analysis, and validation workflow. It does not replace UCT.

Toolkit setup does not install UCT. If UCT is missing when the assessment runs, the agent can install a standalone copy into the project's `var/commerce-upgrade/uct-standalone` directory, but only after you approve the exact commands.

A complete compatibility assessment requires a working UCT executable, successful required scans, and supported normalization of the captured results. The task list produced by the Plan phase is not a compatibility assessment. See [known limitations](limitations.md#compatibility-evidence).

## Key terms {#key-terms}
| Term | Definition |
|---|---|
| Hop | One upgrade from your current [!DNL Commerce] version to the next version that the toolkit applies. A hop includes assessment, planning, analysis, approval, execution, and validation. |
| Intermediate version | A version between your current version and your target version. If a direct upgrade is not possible, you can confirm an intermediate version, and the toolkit completes one hop for it first. |
| Scan results | The output of the [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) (UCT) that the toolkit reads to assess your project. |
| Quarantined finding | A scan finding that the toolkit sets aside because it cannot classify it automatically. You must review it before you continue. (confirm) |
| Chunk | A group of related tasks that the toolkit validates together. Use `--chunk=N` to resume at a specific chunk. (confirm) |
| Deferred item | A task that you postpone to a later hop or to after deployment. Resolve or approve all deferred items before you deploy. (confirm) |
| Deployment runbook | A step-by-step guide that your team follows to deploy the upgraded project. The toolkit creates the runbook but does not deploy your project. |

## Get started

1. Review the prerequisites and [install the toolkit](installation.md) from your host terminal (macOS, Linux, or WSL) or inside your Linux development container.
1. Open the same Commerce checkout in GitHub Copilot or Claude Code.
1. Run `/upgrade-hop` in agent chat. The first run starts with a read-only compatibility assessment. Run it again for each next phase: Plan, then Analyze.
1. Review the results before running `/upgrade-hop-execute` to apply approved changes.

See [usage and upgrade workflow](usage.md) for commands, examples, natural-language prompts, and a workflow diagram.

If live discovery is not yet approved or available, `/upgrade-hop` can provide a provisional roadmap in chat from known, non-secret inputs. It does not run project commands or write project state without the required approvals. A provisional roadmap is not authorization to execute an upgrade. See [planning without live discovery](usage.md#planning-without-live-discovery).

## Guides in this section

| Guide | Description |
| --- | --- |
| [Installation and setup](installation.md) | Development environment requirements, CLI installation, agent setup, verification, and updates. |
| [Usage and upgrade workflow](usage.md) | Assessment, planning, hop analysis, approved execution, natural-language prompts, approvals, reports, and deployment preparation. |
| [Troubleshooting](troubleshooting.md) | Installation, environment, UCT evidence, and interrupted-update recovery. |
| [Known limitations and considerations](limitations.md) | Platform boundaries, incomplete assessments, approvals, data handling, and human-controlled operations. |

## Resources and feedback

- [Commerce Upgrade Toolkit repository](https://github.com/adobe/commerce-upgrade-toolkit)
- [Overview of the Commerce upgrade process](../overview.md)
- [Upgrade runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Toolkit setup guide](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [Report a toolkit issue](https://github.com/adobe/commerce-upgrade-toolkit/issues)

Do not include customer code, credentials, personal data, or confidential material in public issues. Report suspected vulnerabilities through [Adobe's security reporting channel](https://helpx.adobe.com/security/alertus.html).
