---
title: Commerce Upgrade Toolkit limitations and considerations
description: Understand platform support, UCT evidence requirements, data handling, and human-controlled operations before using the Commerce Upgrade Toolkit.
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
# Known limitations and considerations

Review these boundaries before [installing](installation.md) or [starting an upgrade](usage.md). The toolkit assists developers. It does not certify compatibility, replace human review, or automate production deployment.

## Supported scope

- The Commerce Upgrade Toolkit helps you upgrade an existing Adobe Commerce on cloud infrastructure (PaaS) project from one Adobe Commerce version to another. It is not tooling for Adobe Commerce as a Cloud Service (SaaS) extension development.
- Setup requires Node.js 22 or later and a writable Commerce checkout. It runs on Linux, on macOS, or on Windows through Windows Subsystem for Linux (WSL). Native Windows setup is not supported. You can run setup from your host terminal or inside the project’s Linux development container.
- On macOS, setup relies on inode-based `/.vol` (volfs) paths. If your project is on a network or external volume where these paths do not resolve, setup stops with an error rather than using an unsafe fallback. Use a local volume or the temporary Linux container fallback described in the [toolkit setup guide](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container).
- The project path and its parent directories must not contain symbolic links. On macOS, system paths such as `/var`, `/tmp`, and `/etc` are symbolic links. Use `cd -P` to resolve the real path.
- Plugin versions before 1.0.9 refuse macOS hosts.
- Evidence publication also requires supported filesystem capabilities, including directory-relative operations and directory synchronization. Unsupported capabilities block the workflow rather than using an unsafe fallback.
- macOS support has not had an independent security review, and its file-synchronization durability after a power loss is weaker than on Linux.
- Use only a local or development environment without production access or credentials. Do not run setup as root.

## Compatibility evidence

A complete assessment requires working UCT, successful required captures, and supported normalization. The Assess phase of `/upgrade-hop` runs one UCT scan with `--ignore-current-version-compatibility-issues`, or a baseline and target scan pair if the installed UCT does not support that option. A version probe, installation, task list, or generated report is not a completed scan.

Third-party extension and patch rows depend on separately approved steps. If you decline the Composer resolution or the patch dry-run tree, the affected rows show **Not assessed**. PHP compatibility uses PHPStan for the target PHP version; Magento2 PHPCS is a remediation gate, not the PHP compatibility scanner.

The current normalizer adapters cover the documented `MC-43` method-removal and `W-083` class-deprecation diagnostics. Other schemas or diagnostics require human review and fixture-backed adapter support. Quarantined records remain counted blockers, not a clean bill of health. Check the toolkit's [current security guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) when using a different toolkit version.

If UCT was not run, the report shows **UCT: Not attempted** instead of a failure. Incomplete reports must identify unavailable evidence as **Not assessed**, preserve unavailable counts as `null` rather than zero, and retain known quarantine blockers. Failed or unsupported evidence does not mark a hop analyzed, complete, or ready to execute.

## Approvals and human-controlled operations

- Review the environment, assessment, next target, and scan scope before analysis. The toolkit recommends a target but never selects one for you.
- Approve exact changes separately before execution. Neither a report nor an earlier planning approval grants permission to apply fixes. A plain-language request is not an approval. Sensitive changes require a typed `APPROVE` phrase that you enter yourself.
- Back up your local database and the `app/etc/env.php` file, including the encryption key, before each hop.
- Core and vendor changes are flagged, not applied as automatic remediation. Frontend analysis produces a review checklist rather than automatic theme edits.
- Production deployment, infrastructure changes, and encryption-key operations remain human-controlled.
- Complete and validate one approved hop before analyzing the next. The Deploy phase of `/upgrade-hop-execute` requires completed hops and resolved or signed-off deferred items.

## Security gate and source analysis

- The security gate scans proposed code changes with [!DNL Semgrep] rules. These rules match code patterns, so they do not detect the following:
  - Data that flows across files.
  - Missing access-control checks on GraphQL or SOAP-only declarations.
  - A missing `ADMIN_RESOURCE`.
 
  The toolkit does not set up [!DNL Psalm] taint analysis, which tracks untrusted input through your code. To use it, configure [!DNL Psalm] yourself. See [[Security analysis in Psalm](https://psalm.dev/docs/security_analysis/)](https://psalm.dev/docs/security_analysis/).
- The gate scans the proposed files, not the surrounding project. A missing scanner, PHPCS, or PHPUnit is never counted as passed.
- Findings that already existed on identical lines before a change are shown as pre-existing and do not block an unrelated edit. New or edited code is always checked.
- Approval records are stored in the project. The gate rejects incomplete records but cannot prove that a human typed them. Keep agent write access away from the security gate records.
- The toolkit does not provision an MCP server. It reads and searches project files directly. Review your own global and IDE MCP settings, because the toolkit never reads or changes home-directory configuration.

## Developer credentials in Docker environments

Warden, Markshust, and DDEV can mount the host Composer `auth.json` and a forwarded SSH agent into the PHP container. These are development credentials. Code that runs in the container, such as UCT, PHPCS, PHPUnit, and Composer plugins, can technically reach them. The toolkit never reads, lists, or prints these mounts and uses fixed read-only Composer queries.

Use a local or development instance, and keep production-capable keys out of the SSH agent forwarded to it. If you cannot accept this risk, run the steps yourself using the [upgrade runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md).

## Data handling and reports

Reports are local files in the Commerce project, not a hosted assessment service. Review their contents before sharing or adding them to source control. Keep customer code, credentials, personal data, raw captures, and confidential configuration out of public issues and documentation.

The assessment report is HTML only. Conversion to PDF or DOCX is human-operated. The toolkit also records an audit log of paths and hashes, never source code, in `.commerce-upgrade/audit-log.jsonl`. Successful scans and reports do not establish security, compatibility, or production readiness.

File publication is not a transaction across all artifacts. A failure can occur after some files have been written. Inspect the workspace and follow the [recovery guidance](troubleshooting.md#interrupted-updates-or-publication) rather than using mixed or stale evidence.

## Licensing and support

The toolkit is licensed under [Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE). Its license does not cover Adobe Commerce or external AI services and does not establish hosted-service terms or support commitments.

Consult the [toolkit repository](https://github.com/adobe/commerce-upgrade-toolkit) for current behavior and release-specific guidance.
