---
title: Use the Commerce Upgrade Toolkit
description: Assess compatibility, plan and analyze upgrade hops, execute approved changes, and prepare a deployment runbook with the Commerce Upgrade Toolkit.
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

After you complete installation, open your Commerce project root in your coding agent. This is the directory that contains `composer.json` and `bin/magento`. Run the slash commands in the agent chat, not in a terminal. The current agent session coordinates the workflow, so you do not need to select a custom agent.

The toolkit provides three commands:

- `/upgrade-hop` runs the read-only phases (Assess, Plan, and Analyze).
- `/upgrade-hop-execute` applies approved changes and prepares deployment.
- `/upgrade-help` reports where you are.

A hop is one upgrade from one Commerce version to the next.

Start with `/upgrade-hop`. Review and approve each hop separately rather than treating the commands as a script to run without review.

## Command reference

Replace `<version>` with the target release you have reviewed. Do not enter the angle brackets or placeholder literally. Square brackets mark optional arguments.

| Command | Purpose |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | Runs one read-only phase per run: **Assess**, then **Plan**, then **Analyze**. A bare run starts the next phase and stops. It asks for your edition and target, or recommends a version. Use `--require mariadb=10.6` to find the lowest release that meets a service requirement. |
| `/upgrade-hop-execute [version]` | Applies separately approved changes for one hop, with validation and safety gates. Use `--task=ID` to select a task or `--chunk=N` to resume at a chunk. After every hop is complete, its **Deploy** phase produces readiness checks and a human-operated runbook. It does not deploy. |
| `/upgrade-help [topic]` | Read-only guide. Shows where your upgrade stands, the exact next command, and answers how-to questions, such as `/upgrade-help approvals` or `/upgrade-help uct`. |

A bare `/upgrade-hop` never rolls one phase into the next, and `/upgrade-hop-execute` never starts changing code without your confirmation. If you are not sure what to run, use `/upgrade-help`.

## Upgrade workflow

![Upgrade workflow diagram showing the Assess, Plan, Analyze, Approve, Execute, and Deploy phases.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **Assess.** Run `/upgrade-hop`. Confirm the local or development project and environment, your edition, and the target version.

   The toolkit produces a read-only HTML compatibility assessment that rates each area **High**, **Medium**, or **Small** complexity.

1. **Plan.** Run `/upgrade-hop` again.

   The toolkit turns the assessment into an ordered task list and writes the upgrade state. Planning does not authorize changes to application code or dependencies.

1. **Analyze.** Run `/upgrade-hop` again.

   The toolkit gathers [Upgrade Compatibility Tool (UCT)](../upgrade-compatibility-tool/overview.md) findings and produces a pre-hop report. It reuses the assessment scan when the evidence still matches.

1. **Review and approve** the pre-hop report and resolve any blockers.

   Then approve each change you want the toolkit to make. Blockers include missing scan results and quarantined findings the toolkit set aside for review. For help, see [Troubleshoot the Commerce Upgrade Toolkit](troubleshooting.md). A report or task list does not approve changes.

1. **Execute and validate.** Run `/upgrade-hop-execute`. Confirm that you have current backups, and approve each change before the toolkit makes it.

   Rerun `/upgrade-hop-execute` after each task until the toolkit reports that the hop is complete. The toolkit runs one runnable task per invocation in dependency order and validates each group of tasks and the completed hop.

1. **Repeat if needed.**

   If the toolkit cannot upgrade directly to your target version, it recommends an intermediate version. Confirm the intermediate version, then complete the Assess through Execute and validate phases for that hop. When the hop is complete, run `/upgrade-hop` again. The toolkit starts a new hop at the Assess phase and aims for your original target version. Repeat until the toolkit reports that your project is at the target version. Then continue to deploy.

1. **Deploy.** After you complete all planned hops and resolve or approve all deferred items, run `/upgrade-hop-execute`.

   The toolkit checks deployment readiness and creates a deployment runbook. It does not deploy your project. You approve and perform the deployment.

>[!NOTE]
>
>Back up your local database and the `app/etc/env.php` file, including the encryption key, before each hop. Keep backups outside public reports and source control. Production deployment, infrastructure changes, and encryption-key operations remain human-controlled.

## What the assessment covers

The Assess phase is read-only. It evaluates:

- **Adobe Commerce core and platform**—The installed version is read from the project's lockfile. The toolkit recommends a target but never selects one without you.
- **Services and PHP**—Required service versions and the PHP version for the target release.
- **Third-party extensions**—Each extension is resolved with Composer against the target PHP platform. The report shows three separate columns: **Composer resolution, Adobe Commerce (UCT) compatibility, and PHP (PHPStan) compatibility**
- **Patches and customizations**—Patches are checked against a throwaway target-version tree.

The assessment runs one UCT scan with `--ignore-current-version-compatibility-issues`. If the installed UCT does not support that option, the toolkit runs a baseline and target scan pair instead.

Some assessment steps write only to the `var/commerce-upgrade/` directory and stop for your approval of the exact commands. See [approvals you may be asked for](#approvals-you-may-be-asked-for).

## Example: assess, plan, analyze, and execute

In agent chat, begin with:

```text
/upgrade-hop
```

Answer the prompts for your edition and target, and review the assessment report. Suppose you choose `2.4.8` as the target. Run `/upgrade-hop` again to build the task list, and once more to analyze:

```text
/upgrade-hop 2.4.8
```

The version is illustrative, not a recommendation for every project. Choose the version supported by your actual current version, environment, dependencies, and reviewed assessment.

Review the pre-hop report and resolve any blockers, then run the following command. When prompted, review and approve each exact change before the toolkit applies it:

```text
/upgrade-hop-execute 2.4.8
```

The version is optional on later runs. If validation fails, keep the hop incomplete, resolve the failure, and resume through the execution gates. Do not skip ahead.

To find the smallest upgrade that meets a service requirement, such as a MariaDB minimum, use:

```text
/upgrade-hop --require mariadb=10.6
```

If your release already complies, the toolkit proposes a services-only upgrade. For a compliance deadline, the report warns when the date is overdue or inside the two-business-day Adobe Commerce Cloud service-change notice.

## Use natural-language prompts

You can drive the whole upgrade by describing what you want in agent chat. GitHub Copilot selects the matching skill from plain language. In Claude Code, the slash command is the most reliable trigger. Use it if a plain-language request does not start the workflow.

Every approval gate still applies. A plain-language request is **not** an approval. Backups, exact changes, key rotation, and production deployment remain human-confirmed steps. Never include credentials, keys, or tokens in a prompt.

Give the agent the full picture in your first message. Every answer you include is a question the agent does not have to stop and ask:

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

If you are not sure of the target, ask for a recommendation: "I want to upgrade but don't know which version. Recommend one."

### The journey in plain language

Follow the phases in order. Each prompt is an example. Use your own wording and replace `2.4.9` with your target version.

| Phase | Example prompt | What the toolkit does | What you do |
| --- | --- | --- | --- |
| Assess | `Assess upgrading to 2.4.9.` | `/upgrade-hop` creates a read-only HTML assessment of compatibility, services, third-party modules, and patches. | Confirm your edition and target version if the agent asks. |
| Plan | `The assessment looks right. Build the task list.` | `/upgrade-hop` creates an ordered task list from the assessment. It authorizes nothing. | Review the list. |
| Analyze | `Continue with the upgrade.` | `/upgrade-hop` runs the UCT analysis, then stops. | Review the findings. |
| Execute | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute` runs the pre-execution checks, then one task at a time. | Confirm your backup and approve each exact change. |
| Resume | `Continue with the next task.` | `/upgrade-hop-execute` runs the next runnable task. | Approve each exact change. |
| Deploy | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute` runs readiness checks and writes a runbook. It deploys nothing. | Run the runbook yourself. |

At any point, you can ask for status or answers without changing anything:

| Example prompt | What happens |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help` shows read-only status and the exact next step. |
| `Which third-party modules and patches will cause problems?` | The agent answers from the assessment report. Nothing runs. |

### Other things you can ask

| Example prompt | What it starts |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | The direct path. The agent asks once, with evidence, only if the path is blocked or the target is unpublished. |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### When the agent stops to ask

Reply with only the decision. For example, if the agent asks how it may read source files:

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

Stating that the project is a local instance tells the agent there is no production access, but it does not replace verified read exclusions, so the toolkit can still ask. A step that cannot be completed appears in the report as **Not assessed**, **Unknown**, or **Blocked**. It is never reported as passed.

## Approvals you may be asked for

The toolkit stops for approval before sensitive steps. You approve the exact command or change each time.

| Stop | Why | If you decline |
| --- | --- | --- |
| Routine run notice | Identifies the local or development instance, version pair, and routine commands for the run. No response is required. | Not applicable. If the toolkit detects a production signal, it stops. Actions requiring separate approval remain blocked until approved. |
| Install UCT (only when it is missing) | Installs a standalone copy in `var/commerce-upgrade/uct-standalone`. The agent checks the installation afterward. | Pause, or continue incomplete with UCT shown as **Not assessed**. |
| Patch dry-run tree | Runs two Composer commands that build a throwaway target-version tree. | Patch rows stay **Not assessed**. |
| Third-party resolution | Runs Composer resolution against the target PHP platform. | Third-party Composer columns stay **Not assessed**. |
| PHP compatibility tool | Installs PHPStan only in `var/commerce-upgrade/tools/phpstan/`. Project Composer files are unchanged. | PHP compatibility stays **Not assessed**. |
| Exact changes | Each proposed change is approved individually. | The change is not applied. |
| Sensitive changes | Security-sensitive code requires a typed approval. See the following paragraph. | The change is blocked. |

Install UCT once before your first run and that stop disappears on later runs.

For a sensitive change, run the approval command in your own terminal, as shown in the prompt, and type the full phrase `APPROVE` followed by the 12-character code it displays, for example `APPROVE 3fa9c0b17d2e`. Typing only `APPROVE` is rejected. Run `/upgrade-help approvals` for the exact steps.

 The controlled reader blocks known credential paths, including `auth.json`, `.env` files, and `env.php`. Its exclusions do not apply to native agent tools or shell commands. Before using native file tools, use a reviewed, secret-free snapshot and verify host read exclusions. See the [toolkit security guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) in the Upgrade toolkit GitHub source repository. Record backup references as a path outside the repository, or as a URI, `vault:` ID, or `ticket:` ID. Never include credentials.

## Planning without live discovery

If the local or development environment, source access, or discovery scope is not yet approved or available, request a **Provisional roadmap - execution not authorized** in agent chat. Provide the current Commerce version, edition, and desired target if known. You can mark unresolved inputs as unknown or skip them for now.

The provisional response separates known facts from proposals and lists unknowns, blocked actions, missing evidence or approvals, and next steps. It uses supplied non-secret facts and permitted public documentation. It does not inspect an unreviewed checkout, run project commands, or write project state and reports without the required approvals. Missing version evidence produces an unversioned checklist, not invented upgrade hops.

To continue with live discovery, confirm that the exact local or development instance has no production credentials or access. Review the routine run notice and respond to any separate approval requests before the affected actions proceed. Review the resulting assessment before planning. Previously supplied facts do not replace required approvals.

## Reports and how to use them

The Assess, Plan, and Analyze phases write toolkit state and reports in your project without modifying application code or dependencies.

| Stage | Output | Review focus |
| --- | --- | --- |
| Assess | Read-only HTML compatibility assessment, saved as `upgrade-assessment-{date}.html` in `.claude/reports/` or `.github/reports/` | Compatibility findings, complexity ratings, third-party and patch status, services, limitations, and required client input. |
| Plan | Upgrade state saved as `upgrade-state.md` in `.claude/context/` or `.github/context/` and an upgrade roadmap saved as `output/upgrade-roadmap-{date}.html` | Task order, environment assumptions, and risks. |
| Analyze | Pre-hop report | Findings, proposed work, decisions, risks, and blockers for one target. |
| Execute | Post-hop report and updated progress | Applied changes, validation results, and remaining work. Completion requires passing validation. |
| Deploy | Readiness verdict and deployment runbook | Readiness blockers and human-operated deployment instructions. |

Reports are self-contained local files in your Commerce project. Creating or reviewing a report does not authorize changes. The current agent session runs approved scans and normalization, and the documentation agent composes reports. The assessment is available in HTML only.

The toolkit also records an audit log at `.commerce-upgrade/audit-log.jsonl`. It contains paths and hashes, never source code. Temporary working files are stored in `var/commerce-upgrade/`.

Report generation does not clear scan, quarantine, validation, or deployment-approval gates. Do not reuse stale reports after a failed capture or publication. Do not edit `upgrade-state.md` by hand.

## Resume an interrupted upgrade

Run `/upgrade-help` to identify the current phase and the next command, then run that command to resume. For Assess, Plan, or Analyze, use `/upgrade-hop`. For Execute, use `/upgrade-hop-execute <version>`. During execution, use `--chunk=N` to resume at a specific chunk or `--task=ID` to select a task. The toolkit does not allow you to skip unfinished dependencies.

## Prepare deployment

After you complete and validate all approved hops, run:

```text
/upgrade-hop-execute
```

The Deploy phase checks deployment readiness. Review readiness blockers and resolve them before proceeding. The resulting runbook supports human-operated deployment; this command does not deploy the application.

## Further guidance

- [Known limitations and considerations](limitations.md)
- [Troubleshooting](troubleshooting.md)
- [Upgrade runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Detailed toolkit workflow and evidence-gate diagrams](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)
