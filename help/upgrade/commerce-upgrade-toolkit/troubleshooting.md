---
title: Troubleshoot the Commerce Upgrade Toolkit
description: Resolve Commerce Upgrade Toolkit installation, development environment, UCT capture, normalization, and interrupted-update issues.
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
# Troubleshooting

Resolve the reported error before restarting a workflow. A failed setup, scan, or normalization is not a successful assessment and must not be replaced with stale reports.

## Installation and environment issues

Run environment checks inside the same Linux development shell and as the same user that performs setup.

| Symptom | Recovery |
| --- | --- |
| `aio: command not found` inside Docker | Install Adobe I/O CLI for the container's development user and add `$HOME/.local/bin` to `PATH`. Host installation does not install it in the container. |
| CLI or plugin disappears after recreating the container | Persist the development user's home or install the tools in the development image using the environment's supported configuration. Otherwise, reinstall. |
| npm reports `EACCES` | Use the user-owned installation prefix described in [installation](installation.md). Ask the environment maintainer to resolve incorrect home or cache ownership. Do not run setup as root. |
| Node.js is missing or older than 22 | Update the development image, recreate and re-enter the container, then check `node --version` there. Host runtime changes do not update the container. |
| Setup command is unrecognized | Install or update `@adobe/commerce-upgrade-toolkit` for the same container user, then run `aio commerce upgrade tools-setup --help`. A separate Commerce CLI plugin is not required. |
| npm download returns `403` or `404` | Check registry and package availability. If your configured package access requires authentication, use the appropriate npm permissions. Never commit credentials. |
| Linux or `/proc` requirement fails | Enter the project's Linux development shell. Native macOS and Windows setup is unsupported. |
| `composer.json` or `bin/magento` is missing | Select the mounted Commerce project root in the development service, not a host path or a database container. |
| Installed workflows are not visible to the agent | Verify the bind mount or two-way synchronization exposes the same checkout. Wait for synchronization, then restart or reload the agent session. |

For Warden, the [toolkit setup guide](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions) describes updating `NODE_VERSION` in the project's environment configuration. For other images, follow the development environment's image-customization instructions.

## UCT and compatibility evidence

Distinguish a missing executable from a failed scan or unsupported report format. These require different recovery actions.

| Symptom | Recovery |
| --- | --- |
| UCT is missing | Check registered Magento, Composer, and reviewed standalone executables before choosing human-run installation. Toolkit setup does not install UCT. |
| UCT probe or scan fails | Resolve the reported PHP, environment, access, or configuration error. Rerun approved commands and verify a successful capture for the intended version. |
| A scan succeeds but normalization rejects the schema or diagnostic | Preserve the capture as audit-only evidence. Human-reviewed, sanitized fixtures and adapter support are required. Reinstalling UCT is not the remedy. |
| Findings are quarantined | Keep them visible as human-review blockers. Do not treat quarantine as a clean scan or erase its counts. |
| PHP or UCT is shown as not assessed | Review the stated reason and human-run follow-up. Explicitly incomplete reports do not authorize remediation. |
| Baseline or target evidence is missing from `/upgrade-assess` | Repair the failed or missing capture and rerun the assessment with approval. Both captures and supported normalization are required for completeness. |

Choose **manual setup or repair**, **continue incomplete**, or **stop** when required evidence is unavailable. After human-run repair, the agent re-probes the executable. Confirmation that a tool was installed is not evidence that a scan succeeded.

## Documentation research failures

If an official documentation fetch returns HTTP `403`, the controlled curl fallback verifies TLS and redirects. If it also fails, use the installed reviewed browser or manual-document fallback. Do not disable TLS verification or treat an unsuccessful fetch as verified evidence.

## Planning is blocked by missing inputs or approvals

Request a [provisional roadmap](usage.md#planning-without-live-discovery) and provide known, non-secret version and edition details. Leave uncertain values unknown rather than guessing. The response identifies blocked actions and their required evidence or approvals without running project commands or making unauthorized writes.

Before live discovery or scans, confirm the exact local or development environment and approve the displayed routine scope. Do not remove safety instructions or grant blanket shell access to bypass a blocker. Missing UCT evidence still requires an explicit incomplete-assessment choice and does not authorize execution.

## Interrupted updates or publication

An error after publication does not mean that no files changed. Stop affected agent and setup sessions. Inspect the reviewed workspace before retrying; do not automatically roll back user changes, recreate missing markers, or consume mixed or stale reports.

For preserved installations and interrupted legacy cleanup, follow the toolkit's [existing-install repair guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades). Recovery requires review of the exact project, environment, and effects. Do not remove a lock merely because it is old or contains an unfamiliar process identifier.

## Get help

Report reproducible, non-sensitive toolkit issues in the [toolkit repository](https://github.com/adobe/commerce-upgrade-toolkit/issues). Include the toolkit version, coding agent, operating system inside the development shell, runtime versions, and a sanitized description of the failed step.

Do not attach customer source, raw captures, secrets, or confidential configuration. Use [Adobe's security reporting channel](https://helpx.adobe.com/security/alertus.html) for suspected vulnerabilities.
