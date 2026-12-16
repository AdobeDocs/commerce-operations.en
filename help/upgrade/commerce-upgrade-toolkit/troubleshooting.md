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

Resolve reported errors before restarting a workflow. A failed setup, scan, or normalization is not a successful assessment and must not be replaced with stale reports.

## Installation and environment issues

Tools installed on your host computer are not available inside a Docker container, and tools installed for one user are not available to another. Run each check in the same environment, and as the same user, that you used for setup:

If you ran setup in a container, run the checks in that container.

If you ran setup on your host, run the checks in the same host terminal, macOS, Linux, or [!DNL Windows Subsystem for Linux] (WSL).

| Symptom | Recovery |
| --- | --- |
| `aio: command not found` inside Docker | Install Adobe I/O CLI for the container's development user and add `$HOME/.local/bin` to `PATH`. Host installation does not install it in the container. |
| CLI or plugin disappears after recreating the container | Persist the development user's home or install the tools in the development image using the environment's supported configuration. Otherwise, reinstall. |
| npm reports `EACCES` | Use the user-owned installation prefix described in [installation](installation.md). Ask the environment maintainer to resolve incorrect home or cache ownership. Do not run setup as root. |
| Node.js is missing or older than 22 | Update Node.js to version 22 or later in the environment where you run setup. For host setup, update Node.js in your host or WSL shell, then run `node --version`. For container setup, update the development image, recreate and re-enter the container, then run `node --version`. If you use [!DNL Warden], see [Update Node.js in Warden](#update-nodejs-in-warden).<br>Host runtime changes do not update the container. |
| Setup command is unrecognized | Install or update `@adobe/commerce-upgrade-toolkit` for the same user. Then run `aio commerce upgrade tools-setup --help` to confirm the command is available. You do not need a separate [!DNL Commerce] CLI plugin. |
| Setup reports that macOS is unsupported | Plugin versions earlier than 1.0.9 do not support macOS hosts. Run `aio plugins:update` to update the plugin, then run the setup command again. |
| `getaddrinfo ENOTFOUND registry.npmjs.org` or another network error | The environment cannot reach the npm registry. If you are setting up inside a container, run setup from your host terminal instead. |
| npm download returns `403` or `404` | Check registry and package availability. If your configured package access requires authentication, use the appropriate npm permissions. Never commit credentials. |
| Setup reports that the project path cannot be used for protected file writes | The path or a parent directory contains a symbolic link, or the filesystem does not support protected writes. Use the real path (for example, `cd -P /path/to/project`), move the project to a local volume, or use the toolkit's [temporary Linux container fallback](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). Native Windows setup is not supported. Use WSL. |
| `node`, `php`, or a scanner is reported as unavailable, such as `scanner-unavailable` or `php-tokenizer-unavailable` | The tool is not on the `PATH` of the shell that runs the toolkit helpers. Tools installed with Homebrew are in  `/opt/homebrew/bin` (Apple Silicon) or  `/usr/local/bin` for Intel Macs. Add the directory to `PATH` and rerun. The toolkit reports the searched `PATH` but never runs a copy it finds elsewhere. |
| `composer.json` or `bin/magento` is missing | Change to the Commerce project root. For host setup, use the project's path on the host. For container setup, use the path where the project is mounted inside the development container. |
| Installed workflows are not visible to the agent | Verify that the bind mount or two-way synchronization exposes the same checkout. Wait for synchronization, then restart or reload the agent session. |

## Update Node.js in Warden

To update Node.js in a [!DNL Warden] environment:

1. Set `NODE_VERSION=22` in the project `.env` file.
1. Run `warden env up -d`.
1. Run `warden shell` to re-enter the container.
1. Run `node --version` to confirm the version.

For more information, see the [toolkit setup guide](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions). For other images, follow the development environment's image-customization instructions.

## Upgrade Compatibility Tool and compatibility evidence

Distinguish a missing Upgrade Compatibility Tool (UCT) executable from a failed scan or unsupported report format. These require different recovery actions.

| Symptom | Recovery |
| --- | --- |
| UCT is missing | The Commerce Upgrade toolkit checks registered Magento, Composer, and reviewed standalone executables first. Toolkit setup does not install UCT, but the agent can install a standalone copy in `var/commerce-upgrade/uct-standalone` after you approve the exact commands. In-project Composer changes remain human-run.  |
| UCT capture is empty, or the capture path changed | The project directory might not be shared between the host and the container. Do not retry the same capture. Approve the isolated runner. Use `--from-container <php container>` only if its image has compatible PHP and Node.js and starts under the runner's restrictions. Otherwise, use a dedicated runner image. |
--
| UCT runner image not found | The runner never pulls images. Use `--image <local image>` to select a compatible image that is already available, or build the dedicated runner image by following the `uct-install` skill. |
| UCT report is reported as unusable, invalid, or stale | In agent chat, run `/upgrade-hop --phase=assess --rescan` for an assessment or `/upgrade-hop --phase=analyze --rescan` for a pre-hop report. A report counts only when it is well formed and matches the current evidence. |
| UCT shows **Not attempted** | No UCT probe ran. Approve the UCT install or capture step, or choose the **continue incomplete** option. |
| The Cloud metapackage version differs from the installed product version | This is informational (`versionDivergence`), not a blocker. The toolkit reads the installed version from the lockfile. |
| UCT probe or scan fails | Resolve the reported PHP, environment, access, or configuration error. Rerun approved commands and verify a successful capture for the intended version. |
| A scan succeeds but normalization rejects the schema or diagnostic | Preserve the capture as audit-only evidence. Human-reviewed, sanitized fixtures and adapter support are required. Reinstalling UCT is not the remedy. |
| Findings are quarantined | Keep them visible as human-review blockers. Do not treat quarantine as a clean scan or erase its counts. |
| PHP or UCT is shown as not assessed | Review the stated reason and human-run follow-up. Explicitly incomplete reports do not authorize remediation. |
| Baseline or target evidence is missing from the assessment | Resolve the capture problem, then run `/upgrade-hop --phase=assess --rescan` in agent chat. Required captures and supported normalization are necessary for completeness. |
| Third-party or patch rows show **Not assessed** | Review the reason and follow-up for the affected row. Run `/upgrade-hop --phase=assess` in agent chat and approve the missing step, or follow the stated human-run action. |

Choose **manual setup or repair**, **continue incomplete**, or **stop** when required evidence is unavailable. After human-run repair, the agent re-probes the executable. Confirmation that a tool was installed is not evidence that a scan succeeded.

## Security gate and approvals

| Symptom | Recovery |
| --- | --- |
| The gate reports `review-missing` | Run `review_change_plan.py review` for the exact plan first. Any change to the plan or the write policy requires a new review. |
| A finding is marked as pre-existing (`baseline`) and does not block | The finding existed on identical lines before the change. Fix it in its own reviewed change. New or edited code and critical findings always block. |
| PHPCS or PHPUnit is reported as not installed | A missing tool is never counted as passed. Approve a development dependency installation, or record `not-applicable: tool not installed` with a reason. |
| A sensitive change is blocked pending approval | Run the approval command shown in the prompt in your own terminal and type the full phrase, such as `APPROVE 3fa9c0b17d2e`. Typing only `APPROVE` is rejected. Run `/upgrade-help approvals` for the steps. |
| `state-validate` reports a backup reference inside the project | Record the backup as an absolute path outside the repository, or as a URI, `vault:` ID, or `ticket:` ID. Do not include credentials. |
| A hotfix patch in `m2-hotfixes/` must be removed | No agent role can edit that directory. Run the listed commands yourself. |
| You are not sure which command to run next | Run `/upgrade-help`. It is read-only and shows the current phase and the exact next command. |

## Documentation research failures

If an official documentation fetch returns HTTP `404`, the toolkit records `http-not-found`. This is different from `401` or `403` access errors. A wrong-path `404` is treated as such only after a linked replacement page is verified. A documentation fetch gap does not block independently approved UCT work.

If an official documentation fetch returns HTTP `403`, the controlled curl fallback verifies TLS and redirects. If it also fails, use the installed reviewed browser or manual-document fallback. Do not disable TLS verification or treat an unsuccessful fetch as verified evidence.

## Assessment or planning is blocked by missing inputs or approvals

Request a [provisional roadmap](usage.md#planning-without-live-discovery) and provide known, non-secret version and edition details. Leave uncertain values unknown rather than guessing. The response identifies blocked actions and their required evidence or approvals without running project commands or making unauthorized writes.

Before live discovery or scans, confirm the exact local or development environment, review the routine run notice, and respond to any separate approval requests. Do not remove safety instructions or grant blanket shell access to bypass a blocker. If required UCT evidence is unavailable, explicitly choose whether to continue with an incomplete assessment. That choice does not authorize execution.

## Interrupted updates or publication

An error after publication does not mean that no files changed. Stop affected agent and setup sessions. Inspect the reviewed workspace before retrying. Do not automatically roll back user changes, recreate missing markers, or consume mixed or stale reports.

For preserved installations and interrupted legacy cleanup, follow the toolkit's [existing-install repair guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades). Recovery requires review of the exact project, environment, and effects. Do not remove a lock only because it is old or contains an unfamiliar process identifier.

## Get help

Report reproducible, non-sensitive toolkit issues in the [toolkit repository](https://github.com/adobe/commerce-upgrade-toolkit/issues). Include the toolkit version, coding agent, operating system inside the development shell, runtime versions, and a sanitized description of the failed step.

Do not attach customer source, raw captures, secrets, or confidential configuration. Use [Adobe's security reporting channel](https://helpx.adobe.com/security/alertus.html) for suspected vulnerabilities.
