---
title: Install and set up the Commerce Upgrade Toolkit
description: Install the Commerce Upgrade Toolkit in a Linux development environment and configure an existing Commerce project for GitHub Copilot or Claude Code.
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

Install the Commerce Upgrade Toolkit inside your existing Linux development environment, then configure the Commerce checkout that your coding agent uses.

## Prerequisites

| Requirement | Details |
| --- | --- |
| Development environment | Linux with working `/proc`, Node.js 22 or later, and npm. On macOS or Windows, use the project's Linux development container. Native setup is not supported. |
| Commerce project | An existing local or development checkout with `composer.json` and `bin/magento`, writable by the normal development user. |
| Coding agent | GitHub Copilot or Claude Code, installed and authenticated. |
| Documentation research | Python 3 with a trusted CA store and curl, available where the coding agent runs research. |
| Compatibility assessment | Working UCT, successful required scans, and supported normalization. UCT is not required for installation or planning-only roadmaps. |

>[!WARNING]
>
>Use a development environment without production access or credentials. Do not run setup as root or use `sudo` to install the toolkit.

## Enter the Linux development shell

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

## Install Adobe I/O CLI

Run these commands separately inside the Linux development shell.

1. Add the user-owned installation directory to `PATH`:

   ```bash
   export PATH="$HOME/.local/bin:$PATH"
   ```

   Persist this line in the development user's shell startup file, such as `~/.bashrc`.

1. Install Adobe I/O CLI:

   ```bash
   npm install --global --prefix "$HOME/.local" @adobe/aio-cli
   ```

   If the CLI is already installed for this development user, skip installation.

1. Verify the CLI:

   ```bash
   aio --version
   ```

## Install the toolkit plugin

In the same Linux shell, install the plugin and verify that its setup command is available:

```bash
aio plugins:install @adobe/commerce-upgrade-toolkit
aio commerce upgrade tools-setup --help
```

If the plugin is already installed, skip installation and verify the setup help.

No separate Commerce CLI plugin is required. Do not substitute the `aio commerce extensibility tools-setup` command: that command configures different tooling for Commerce extensibility.

## Set up the Commerce project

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

1. Select **GitHub Copilot** or **Claude Code** when prompted. To select an agent explicitly:

   ```bash
   aio commerce upgrade tools-setup --agent "GitHub Copilot"
   ```

   For Claude Code, use `--agent "Claude Code"`.

Setup downloads the toolkit from npm, installs the selected workflows, and verifies their installed version and managed-file integrity. It does not install UCT or change your project's npm dependencies or lock file.

| Agent | Installed files | Version marker |
| --- | --- | --- |
| GitHub Copilot | `.github/` instructions, agents, skills, and helpers | `.github/context/.ccua-version` |
| Claude Code | `.claude/` workflows and helpers, plus `CLAUDE.md` | `.claude/context/.ccua-version` |

Continue only after setup reports completion. A downloaded package or version marker alone does not prove that setup succeeded. Resolve reported errors before starting a workflow.

### Setup options

| Option | Purpose |
| --- | --- |
| `--agent`, `-a` | Select `GitHub Copilot` or `Claude Code`. Prompts if omitted. |
| `--project`, `-p` | Select an existing Commerce project. Defaults to the current directory. |
| `--tools-version`, `-v` | Select an exact toolkit version or npm tag. Defaults to `latest`. |

## Open the project in your coding agent

Open the same Commerce checkout in GitHub Copilot or Claude Code, then restart or reload the agent session.

The agent can remain on the host if the installed files are visible through the project's bind mount or two-way synchronization. Wait for synchronization before reloading. Host visibility does not grant permission to execute commands in the development environment.

In **agent chat, not the terminal**, run:

```text
/upgrade-hop
```

This creates a planning-only roadmap. Continue with [usage and upgrade workflow](usage.md) after reviewing the plan.

## Update the toolkit

Re-enter the same Linux development shell as the same user. From the Commerce project root, rerun setup and select the same agent:

```bash
aio commerce upgrade tools-setup
```

Setup preserves project-owned instructions and state, reports changes to managed files, and rejects downgrades. Restart or reload the coding agent afterward.

To update the CLI plugin itself, run:

```bash
aio plugins:update
```

Plugin updates are separate from updating project-installed workflows. Rerun project setup after updating the plugin.

Before resuming a preserved installation, stop existing agent sessions and review the toolkit's [existing-install repair guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md). Updating managed assets does not revoke previously granted host permissions or remove all legacy hooks.

See [troubleshooting](troubleshooting.md) if installation or updating fails.
