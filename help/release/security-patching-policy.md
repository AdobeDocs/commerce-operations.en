---
title: "Adobe Commerce Security Patching Policy"
description: "Learn about monthly Composer security releases, the separate isolated critical security fixes category, and transitional isolated security patch files."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---
# Adobe Commerce security patching policy

Adobe Commerce delivers security fixes according to each release line's lifecycle stage:

- **Standard or extended support:** Monthly cumulative security patch releases (`-pN`), delivered through Composer, and monthly isolated critical security fixes for vulnerabilities with a Common Vulnerability Scoring System (CVSS) score from 9.0 to 10.0, inclusive. The isolated fixes apply only to the immediately preceding `-p` release for the applicable release line.
- **Security-only transitional period:** Limited, non-cumulative isolated security patch files for Adobe Commerce 2.4.4, 2.4.5, and 2.4.6, available only during each release line's [security-only transitional period](lifecycle-policy.md#security-only-transitional-period).

The existing isolated security patch file category is discontinued for standard and extended support beginning in January 2027 and remains available only during the security-only transitional period. The new isolated critical security fixes are a separate category that supplements, rather than replaces, cumulative Composer releases; they do not reinstate the discontinued patch file program. See the [patch release schedule](schedule.md) for release dates and the [lifecycle policy](lifecycle-policy.md) for support periods and eligibility.

## Monthly security patch releases

For release lines in standard or extended support, Adobe releases security patches monthly as versioned Composer packages, identified by the `-pN` suffix.

These cumulative releases include all previously released security, compliance, and quality hotfixes for the applicable release line. Customers should upgrade to the latest security patch release to maintain the current security baseline.

Extended support security patches are available to Adobe Commerce customers only, not to Magento Open Source installations.

## Monthly isolated critical security fixes

Beginning in January 2027, Adobe also releases monthly isolated critical security fixes for release lines in standard or extended support. This new category of targeted, non-cumulative fixes addresses only Critical vulnerabilities with a CVSS score from 9.0 to 10.0, inclusive. These fixes do not include unrelated security fixes, quality fixes, or feature updates.

The same critical fixes are included in the corresponding cumulative Composer `-pN` release. The isolated critical fixes let customers remediate critical vulnerabilities quickly when applying the new full Composer security patch release immediately is not possible. They are not a substitute for upgrading to the latest cumulative release, which contains the complete security baseline.

Each isolated critical fix applies only to the immediately preceding `-p` release for the same release line, not to any older `-p` release or to a full patch release without a `-p` suffix. For example, when a new `-pN` release is published, its accompanying isolated critical fixes target `-p(N-1)`. A release line must have a preceding `-p` release to use this option. Review the security bulletin and patch instructions for the exact required version and affected components.

Because these fixes are non-cumulative, applying the newest fix does not include earlier fixes. Apply every applicable missing fix according to its prerequisites, and plan an upgrade to the latest cumulative `-pN` release.

## Isolated security patches during the security-only transitional period

Transitional isolated security patch files are available only for Adobe Commerce 2.4.4, 2.4.5, and 2.4.6 during their respective [security-only transitional period](lifecycle-policy.md#security-only-transitional-period), after extended support ends. This is a separate policy from the monthly isolated critical fixes for supported release lines.

An isolated security patch file contains only the code needed to resolve one or more specific security vulnerabilities, delivered as a specific code-diff file rather than a full Composer package.

During this period, isolated security patch files replace monthly `-pN` releases for the eligible release line. They are non-cumulative: each file contains only its specified fixes, and customers must apply all applicable files in the required sequence.

| Adobe Commerce release line | End of security-only transitional period |
| --- | --- |
| 2.4.4 | May 31, 2027 |
| 2.4.5 | May 31, 2027 |
| 2.4.6 | May 31, 2028 |

Version 2.4.6 continues to receive monthly `-pN` releases and isolated critical security fixes while in extended support. It becomes eligible for transitional isolated security patch files after extended support ends on August 31, 2027, when it enters its security-only transitional period.

The security-only transitional period is a one-time, limited exception—not an extension of standard or extended support. Isolated security patch releases end when the transitional period ends. Customers must upgrade to a supported release or migrate before that date. See the [lifecycle policy](lifecycle-policy.md#end-of-support-dates) for the complete timeline.

## Apply security updates

How you apply security updates depends on your release line's support status: standard, extended, or the security-only transitional period.

### Release lines in standard or extended support

1. Review the [release schedule](schedule.md), security bulletin, and release notes for your release line.

1. Upgrade to the latest monthly `-pN` release through Composer, following the [security patch upgrade instructions](../upgrade/implementation/perform-upgrade.md#example---security-patch). If you cannot upgrade immediately, use the isolated critical fixes described below to address the applicable Critical vulnerabilities.

1. Validate the upgrade in staging before deploying to production.

### Apply isolated critical fixes on a supported release line

1. **Confirm eligibility and baseline.** Verify that your release line is in standard or extended support and that your installed version is the immediately preceding `-p` release relative to the new cumulative release. If you are on an older version, upgrade to the required baseline or the latest cumulative release; the isolated critical fixes do not apply to arbitrary older versions.
1. **Review the security bulletin and patch instructions.** Confirm the Critical vulnerabilities (CVSS 9.0 to 10.0, inclusive), affected components, required version, and prerequisites.
1. **Apply all applicable missing fixes.** Follow the fix-specific installation instructions. These fixes are targeted and non-cumulative; one fix does not replace earlier applicable fixes.
1. **Validate and deploy.** Test in staging, deploy through your normal change process, and verify that the fixes are installed.
1. **Plan the cumulative upgrade.** Upgrade to the latest `-pN` release to receive the complete set of security, compliance, and quality hotfixes.

### Release lines in the security-only transitional period

1. **Confirm eligibility.** Verify that your release line is within its security-only transitional period.
1. **Review the security bulletin and installation instructions.** Identify affected vulnerabilities, components, and any patch prerequisites.
1. **Confirm your baseline version.** Isolated security patch files are tested exclusively against the latest security patch release—the latest `-p` version—for the applicable release line. Upgrade to that baseline before applying isolated files.
1. **Check installed fixes.** Use the [Commerce Version Tool](../tools/commerce-version-tool/intro.md) to identify installed and missing patches. Cloud customers should also review their installed [Cloud Patches for Commerce version](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) before manually applying a fix that may already be included.
1. **Apply all applicable missing patches in sequence.** Follow the installation instructions and use the files matching your installed component versions. Applying only the newest isolated file does not include earlier fixes.
1. **Validate and deploy.** Test in staging, deploy through your normal change process, and verify the resulting patch status.

## Frequently asked questions

### Do supported release lines continue to receive the existing isolated security patch files?

No. The existing isolated security patch file category is discontinued for standard and extended support beginning in January 2027. Instead, these release lines receive monthly cumulative `-pN` releases and the new, separate isolated critical security fixes category. The new fixes address only Critical vulnerabilities with CVSS scores from 9.0 to 10.0, inclusive, and apply only to the immediately preceding `-p` release.

### Can I apply an isolated critical fix to any older patch release?

No. For standard and extended support, only the immediately preceding `-p` release is eligible. Review the patch instructions for the exact baseline. Transitional patches follow their separate latest-`-p` baseline policy.

### Does every older release line receive isolated security patches?

No. Monthly isolated critical fixes are available for release lines in standard or extended support on the required preceding `-p` baseline. After extended support ends, transitional isolated patches are available only for Adobe Commerce 2.4.4, 2.4.5, and 2.4.6 during their published security-only transitional periods.

### Can I use a cumulative release instead of applying isolated fixes?

For standard and extended support, the same critical fixes are included in the corresponding cumulative `-pN` release. Upgrade to that release if possible; otherwise, use the applicable isolated critical fixes to remediate quickly rather than leave Critical vulnerabilities unpatched.

During the security-only transitional period, fixes are delivered through isolated files rather than monthly cumulative `-pN` releases. Do not assume that a later cumulative release includes these fixes for your release line. Apply all applicable transitional isolated patches or upgrade to a supported release.

### Does applying isolated patches extend my release line's lifecycle?

No. Applying patches does not change the published end date. Isolated security patch releases stop at the end of the security-only transitional period.

### Does this change eliminate emergency hotfixes?

No. Emergency hotfixes are a separate patch type governed by the [Adobe Commerce release policy](versioning-policy.md#hotfix). This change concerns the delivery of scheduled security updates.

## Related resources

- [Adobe Commerce lifecycle policy](lifecycle-policy.md)
- [Adobe Commerce release policy](versioning-policy.md)
- [Patch release schedule](schedule.md)
- [Commerce Version Tool](../tools/commerce-version-tool/intro.md)
- [Adobe Security Bulletins and Advisories](https://www.adobe.com/trust/security/bulletins-and-advisories.html)

