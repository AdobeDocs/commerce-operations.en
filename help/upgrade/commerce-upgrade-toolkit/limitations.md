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

Review these boundaries before [installation](installation.md) or [starting an upgrade](usage.md). The toolkit assists developers; it does not certify compatibility, replace human review, or automate production deployment.

## Supported scope

- The toolkit is for version upgrades of Adobe Commerce on cloud infrastructure (PaaS). It is not tooling for Adobe Commerce as a Cloud Service (SaaS) extension development.
- Setup requires Linux, working `/proc`, Node.js 22 or later, and a writable Commerce checkout. Native macOS and Windows setup is not supported; use the project's Linux development container.
- Evidence publication also requires supported POSIX filesystem capabilities, including directory-relative operations and directory synchronization. Unsupported capabilities block the workflow rather than using an unsafe fallback.
- Use only a local or development environment without production access or credentials. Do not run setup as root.

## Compatibility evidence

A complete assessment requires working UCT, successful required captures, and supported normalization. `/upgrade-assess <version>` requires both baseline and target evidence. A version probe, installation, roadmap, or generated report is not a completed scan.

The current normalizer adapters cover the documented `MC-43` method-removal and `W-083` class-deprecation diagnostics. Other schemas or diagnostics require human review and fixture-backed adapter support. Quarantined records remain counted blockers, not a clean bill of health. Check the toolkit's [current security guidance](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) when using a different toolkit version.

Incomplete reports must identify unavailable evidence as **Not assessed**, preserve unavailable counts as `null` rather than zero, and retain known quarantine blockers. Failed or unsupported evidence does not mark a hop analyzed, complete, or ready to execute.

## Approvals and human-controlled operations

- Review the environment, roadmap, next target, and scan scope before analysis.
- Approve exact changes separately before execution. Neither a report nor an earlier planning approval grants permission to apply fixes.
- Back up the database and `app/etc/env.php`, including the encryption key, before each hop.
- Core and vendor changes are flagged, not applied as automatic remediation. Frontend analysis produces a review checklist rather than automatic theme edits.
- Production deployment, infrastructure changes, and encryption-key operations remain human-controlled.
- Complete and validate one approved hop before analyzing the next. Deployment preparation requires completed hops and resolved or signed-off deferred items.

## Data handling and reports

Reports are local files in the Commerce project, not a hosted assessment service. Review their contents before sharing or adding them to source control. Keep customer code, credentials, personal data, raw captures, and confidential configuration out of public issues and documentation.

Assessment PDF and DOCX conversion is human-operated. Successful scans and reports do not establish security, compatibility, or production readiness.

File publication is not a transaction across all artifacts. A failure can occur after some files have been written. Inspect the workspace and follow the [recovery guidance](troubleshooting.md#interrupted-updates-or-publication) rather than using mixed or stale evidence.

## Licensing and support

The toolkit is licensed under [Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE). Its license does not cover Adobe Commerce or external AI services and does not establish hosted-service terms or support commitments.

Consult the [toolkit repository](https://github.com/adobe/commerce-upgrade-toolkit) for current behavior and release-specific guidance.
