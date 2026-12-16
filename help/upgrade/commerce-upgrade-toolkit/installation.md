---
title: Install and Set Up the Commerce Upgrade Toolkit
description: Learn how to install the Commerce Upgrade Toolkit and configure your Adobe Commerce project for AI-assisted upgrades with GitHub Copilot or Claude Code.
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

# Installation and setup

Set up the Commerce Upgrade Toolkit to assess, plan, and perform Adobe Commerce upgrades with GitHub Copilot or Claude Code. Choose your host terminal or an existing Linux development container to install the toolkit plugin and configure the Commerce project your coding agent uses.

>[!NOTE]
>
>The Commerce Upgrade Toolkit is currently available in beta. Features, commands, and behavior might change before general availability.

The Commerce Upgrade Toolkit uses the [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) (UCT) to assess your project, then guides you through planning and applying the upgrade.

## Prerequisites

The following requirements apply to installation. Additional requirements for your first assessment are listed under [Open the project in your coding agent](#open-the-project-in-your-coding-agent).

| Requirement | Details |
| --- | --- |
| Development environment | Node.js 22 or later and npm, installed on your host (macOS, Linux, or Windows through WSL) or inside the project's Linux development container. Native Windows setup is not supported. |
| Commerce project | An existing local or development checkout with `composer.json` and `bin/magento`, writable by the normal development user. For host setup, the project path and its parent directories must not contain symbolic links. |
| Coding agent | GitHub Copilot or Claude Code, installed and authenticated. |

>[!NOTE]
>
>Use a development environment without production access or credentials. Do not run setup as root or use `sudo` to install the toolkit. Before you start an upgrade, back up your local database and the `app/etc/env.php` file.

## What setup does

The `aio commerce upgrade tools-setup` command downloads the toolkit from npm and installs workflow files for your selected coding agent in your Commerce project. It verifies the installed version and managed-file integrity, then copies `upgrade-workflow.md` and `upgrade-runbook.md` into the project's `docs/` folder. Setup writes toolkit files but does not install UCT or modify application code, project npm dependencies, or the project npm lock file.

When prompted to select an agent toolkit for your project, choose [!UICONTROL GitHub Copilot] or [!UICONTROL Claude Code]. The `@adobe/commerce-upgrade-toolkit` plugin provides the setup command and is the only plugin required. Do not substitute `aio commerce extensibility tools-setup`, which configures different tooling for Commerce extensibility.

| Agent | Installed files | Version marker |
| --- | --- | --- |
| GitHub Copilot | `.github/` instructions, agents, skills, and helpers | `.github/context/.commerce-upgrade-version` |
| Claude Code | `.claude/` workflows and helpers, plus `CLAUDE.md` | `.claude/context/.commerce-upgrade-version` |

Continue only after setup reports completion. A downloaded package or version marker alone does not prove that setup succeeded. Resolve reported errors before starting a workflow.

## Choose where to run setup

Choose one setup environment below. In either environment, install Adobe I/O CLI and the toolkit plugin, then run setup and select [!UICONTROL GitHub Copilot] or [!UICONTROL Claude Code]. Both options copy workflow files into the same Commerce project. You do not need to install the toolkit in both places.

For Option A, Node.js, Adobe I/O CLI, and the toolkit plugin run on your host. You do not need to install them in your Commerce container.

- **Option A: Host terminal** — Use macOS, Linux, or Windows through WSL. Choose this option if you work on macOS or the development container cannot reach the npm registry.
- **Option B: Linux development container** — Use this option if you prefer to install the CLI and plugin inside the container. The container must have Node.js 22 or later and access to the npm registry.

| Component | Where it runs |
| --- | --- |
| Adobe I/O CLI, toolkit plugin, and setup | On the host for Option A, or inside the development container for Option B. |
| Coding agent | On the host, with access to the same Commerce checkout and installed workflow files. |
| Magento, Composer, and UCT commands | In the project's existing development environment, through the command wrapper detected by the workflows, or directly in a plain Linux shell. |

After completing your chosen option, continue to [Open the project in your coding agent](#open-the-project-in-your-coding-agent).

## Option A: Set up from the host terminal

Run the following steps in your host terminal. On Windows, use WSL rather than a native Windows shell. Your Commerce container stays as it is.

1. Check Node.js and npm:

   ```bash
   node --version
   npm --version
   ```

   Confirm Node.js is version 22 or later before continuing. If Node.js is missing or older than version 22, install or update it.

1. Install Adobe I/O CLI and verify it:

   ```bash
   npm install --global @adobe/aio-cli
   aio --version
   ```

   If `aio` is already installed, skip installation and run `aio --version`. If npm reports `EACCES`, use the [user-home installation steps](#install-adobe-io-cli) instead of `sudo`. Those steps also work on the host.

1. Install the toolkit plugin and verify that setup is available:

   ```bash
   aio plugins:install @adobe/commerce-upgrade-toolkit
   aio commerce upgrade tools-setup --help
   ```

   If the plugin is already installed, update it with `aio plugins:update`, then verify the setup help. Plugin versions before 1.0.9 refuse macOS hosts.

1. Go to the Commerce project root on the host and run setup:

   ```bash
   cd /path/to/commerce/project
   ls composer.json bin/magento
   aio commerce upgrade tools-setup
   ```

   Use the project's host path without symbolic links in it or its parent directories. Use `cd -P /path/to/commerce/project` to resolve a linked path before running setup. Choose **[!UICONTROL GitHub Copilot]** or **[!UICONTROL Claude Code]** when prompted. See [example setup output](#example-setup-output).

If the project's filesystem cannot provide the protected writes required by setup, use a local volume or the toolkit's [temporary Linux container fallback](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). On macOS, some network or external volumes do not support the required inode-based `/.vol` paths.

Confirm that setup reports completion, then continue to [Open the project in your coding agent](#open-the-project-in-your-coding-agent). You do not need to complete Option B.

## Option B: Set up inside the Linux development container

Run the following steps inside the project's Linux development shell. Installing or updating tools on the host does not change the container's runtime.

### Enter the Linux development shell

Start your project's existing development environment. From the **host terminal**, enter its Linux shell using the command documented for that environment.

| Environment | Example shell command |
| --- | --- |
| Warden | `warden shell` |
| Cloud Docker for Commerce | `./bin/magento-docker bash` if provided by the project; otherwise `docker compose run --rm deploy bash`. |
| Markshust Docker Magento | `bin/bash` |
| Other Docker Compose environments | Identify the development service with `docker compose ps`, then run `docker compose exec <service> bash`. |
| Other Docker environments | Identify the development container with `docker ps`, then run `docker exec -it <container> bash`. |
| Linux without Docker | Use the normal terminal at the Commerce project root. |

Replace placeholders with your actual service or container name. Choose a service that mounts Commerce source, not a database or cache service. Use `sh` if Bash is unavailable, and follow your environment's documentation when its shell helpers differ.

Inside the development shell, verify the operating system and runtime:

```bash
uname -s
node --version
npm --version
```

Continue only if `uname -s` reports `Linux` and Node.js is version 22 or later. Installing or updating Node.js on the host does not change the container runtime.

>[!NOTE]
>
>`docker compose run --rm deploy bash` starts a temporary container. Keep that shell open through setup. Persist the development user's home using your environment's supported configuration, or expect to reinstall the CLI and plugin after container recreation.

### Install Adobe I/O CLI

Run these commands separately inside the Linux development shell.

1. Add the user-owned installation directory to `PATH`:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   Persist this line in the development user's shell startup file, such as `~/.bashrc` or `~/.zshrc`.

1. Install Adobe I/O CLI:

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   If the CLI is already installed for this development user, skip installation.

1. Verify the CLI:

   ```bash
   aio --version
   ```

### Install the toolkit plugin

In the same Linux shell, install the plugin and verify that its setup command is available:

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

If the plugin is already installed, update it with `aio plugins:update`, then verify the setup help.

### Set up the Commerce project

Run setup from your Commerce project root to install the workflows for your selected coding agent.

1. Go to the Commerce project root **inside Linux**:

   ```bash
   cd /path/to/commerce/project/in/container
   ls composer.json bin/magento
   ```

   Use the container's project path, not a host path such as `/Users/...`. Skip `cd` if you are already at the project root.

1. Run setup:

   ```bash
   aio commerce upgrade tools-setup
   ```

1. Select **[!UICONTROL GitHub Copilot]** or **[!UICONTROL Claude Code]** when prompted. To select an agent explicitly:

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   For Claude Code, use `--agent "Claude Code"`. See [example setup output](#example-setup-output).

The CLI and plugin are installed in the container user's home, separately from Commerce source. If that home is not persisted, reinstall the CLI and plugin after the container is recreated.

Confirm that setup reports completion, then continue to [Open the project in your coding agent](#open-the-project-in-your-coding-agent). You do not need to complete Option A.

## Open the project in your coding agent

Open the same Commerce checkout in GitHub Copilot or Claude Code, then restart or reload the agent session.

Before starting your first assessment, review these requirements. They are not required to install the toolkit.

| Requirement | Details |
| --- | --- |
| Backups | A backup of your local database and `app/etc/env.php`, including the encryption key, taken before you start each upgrade hop. Store the backups outside the project repository. |
| Documentation research | Python 3 with a trusted CA store and curl, available where the coding agent runs research. |
| Compatibility assessment | A complete assessment requires working UCT, successful required scans, and supported normalization. If UCT is missing, the agent can install a standalone copy into the project after you approve the exact commands. |

For either setup option, the agent can run on the host if the installed files are visible in the same checkout through the project's bind mount or two-way synchronization. Wait for synchronization before reloading.

The workflows detect Warden, Cloud Docker, Markshust, other Docker setups, or a plain Linux shell, and run Magento, Composer, and UCT commands in that development environment through the appropriate wrapper, such as `warden shell --`. Installing workflow files on the host does not grant permission to run project operations outside the approved development environment.

In **agent chat, not the terminal**, run:

```text
/upgrade-hop
```

The first run starts the Assess phase, a read-only compatibility assessment. The agent asks for your edition and target version, or recommends a target. Run `/upgrade-hop` again for each next phase. Continue with [usage and upgrade workflow](usage.md) for the full workflow, or run `/upgrade-help` at any time to see the next step.

You can also describe what you want in plain language, for example: "Assess upgrading this project to Adobe Commerce 2.4.9." See [natural-language prompts](usage.md#use-natural-language-prompts).

## Reduce editor approval prompts (optional)

Your coding agent or editor may separately request permission to run terminal commands. To reduce these prompts, configure approvals for exact, read-only commands using your agent or editor permission settings.

The following examples use the Claude Code installation:

- `node .claude/scripts/assess_tools.mjs next-steps`
- `php -v`

For GitHub Copilot, use `.github/` instead of `.claude/` in the helper path.

Keep `bin/magento --version` subject to per-run approval because it executes PHP from the checkout and its dependencies.

If a command runs through an environment wrapper, include the wrapper when configuring its approval. For example, match `warden shell -c 'php -v'` rather than `php -v` if that is the exact command the agent runs. Leave commands that run directly on the host unwrapped.

>[!NOTE]
>
>Do not approve commands broadly or turn on an allow-all option. Keep approval limited to exact, read-only commands. These permissions do not replace toolkit workflow approvals.

## Update the toolkit

Update the CLI plugin in the same place you installed it (the host for Option A, or the container for Option B) and as the same user:

```bash
aio plugins:update
```

Plugin versions before 1.0.9 refuse macOS hosts, so update the plugin before rerunning setup.

From the Commerce project root in that same environment, rerun setup and select the same agent:

```bash
aio commerce upgrade tools-setup
```

Setup preserves project-owned instructions and state, reports changes to managed files, and rejects downgrades. Plugin updates are separate from updating project-installed workflows. Rerun project setup after updating the plugin, then restart or reload the coding agent.

Before resuming a preserved installation, stop existing agent sessions and review the toolkit's [existing-install repair guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md). Updating managed assets does not revoke previously granted host permissions or remove all legacy hooks.

See [troubleshooting](troubleshooting.md) if installation or updating fails.

## Setup command options {#setup-options}

Use these options with `aio commerce upgrade tools-setup` to select the coding agent, project directory, or toolkit version.

| Option | Purpose |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot` or `Claude Code`. Prompts if omitted. |
| `--project`, `-p` | Select an existing Commerce project. Defaults to the current directory. |
| `--tools-version`, `-v` | Select an exact toolkit version or npm tag. Defaults to `latest`. |

## Example setup output

The following examples show setup output for GitHub Copilot and Claude Code after the plugin is installed. Project paths are placeholders; version numbers, package counts, and timing vary by installation.

### GitHub Copilot

This example shows a completed GitHub Copilot installation, including the copied workflow files and next steps.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 2
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 1s
Downloaded toolkit v1.0.15 for GitHub Copilot
Installing toolkit in /path/to/commerce/project...

✅ Adobe Commerce Upgrade Toolkit (GitHub Copilot) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .github/commerce-upgrade-legal/LICENSE
     - .github/commerce-upgrade-legal/COPYRIGHT
     - .github/agents/
     - .github/skills/
     - .github/instructions/
     - .github/hooks/
     - .github/scripts/
     - .github/context/
     - .github/copilot-settings-notes.md
     - .github/copilot-instructions.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in VS Code with GitHub Copilot Chat enabled.
     2. Run the upgrade-hop skill. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Run upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Run the upgrade-help skill anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
     5. See .github/copilot-settings-notes.md for the Bash-permissions/hooks gaps Copilot cannot mechanically enforce.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (github-copilot)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: GitHub Copilot
Restart your coding agent, then run /upgrade-hop to begin.
```

### Claude Code

This example uses a project that already contains `CLAUDE.md`. Setup preserves the existing file.

```shell-session
aio commerce upgrade tools-setup

Adobe Commerce Upgrade Tools Setup

Working directory: /path/to/commerce/project
Which agent toolkit would you like to install into this project?
  1. Claude Code
  2. GitHub Copilot
Enter 1 or 2 (or a name) [1]: 1
Downloading @adobe/commerce-upgrade-toolkit@latest from npm...

added 45 packages in 3s
Downloaded toolkit v1.0.15 for Claude Code
Installing toolkit in /path/to/commerce/project...
  ℹ️  CLAUDE.md already exists — skipped (keeping existing).

✅ Adobe Commerce Upgrade Toolkit (Claude Code) setup complete

   Project:  /path/to/commerce/project

   Copied assets:
     - .claude/commerce-upgrade-legal/LICENSE
     - .claude/commerce-upgrade-legal/COPYRIGHT
     - .claude/commands/
     - .claude/agents/
     - .claude/skills/
     - .claude/guardrails/
     - .claude/hooks/
     - .claude/scripts/
     - .claude/context/
     - .claude/settings.json
     - .claude/settings.json
     - CLAUDE.md
     - docs/upgrade-workflow.md
     - docs/upgrade-runbook.md
     - .gitignore (updated)

   Next steps:
     1. Open the project in your terminal and run: claude
     2. Type /upgrade-hop. It assesses your upgrade first (read-only), then plans, then analyses; run it again for each next phase.
     3. Type /upgrade-hop-execute to implement fixes for the analysed hop; once all hops are complete it prepares the deploy runbook.
     4. Not sure what to do next? Type /upgrade-help anytime; see docs/upgrade-runbook.md and docs/upgrade-workflow.md.
   Security boundaries/repair: docs/security-migration.md (review before upgrades)
✅ Agent instruction files match toolkit v1.0.15 (claude-code)

Commerce Upgrade Tools setup complete (v1.0.15)!
Project: /path/to/commerce/project
Agent: Claude Code
Restart your coding agent, then run /upgrade-hop to begin.
```
