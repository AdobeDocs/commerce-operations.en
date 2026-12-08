---
title: "Security Patching Policy"
description: "Learn about monthly Adobe Commerce security patches, isolated critical security fixes, and isolated security patches, and how to apply each update."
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
# Security patching policy

Beginning in January 2027, Adobe Commerce will deliver security fixes according to each release line's lifecycle stage:

- **Standard or extended support:** Monthly cumulative security patch releases (`-pN`), delivered through Composer. When there is a critical vulnerability with a high Common Vulnerability Scoring System (CVSS) score, Adobe also releases optional isolated critical security fixes.
- **Security-only transitional period:** Limited, non-cumulative isolated security patches for Adobe Commerce 2.4.4 and 2.4.5, available only during each release line's [security-only transitional period](lifecycle-policy.md#security-only-transitional-period), after extended support ends. Adobe Commerce 2.4.6 receives security-only `-pN` releases instead during its transitional period.

## Monthly security patch releases

Beginning in January 2027, Adobe will release security patches monthly for release lines in standard or extended support as versioned Composer packages, identified by the `-pN` suffix.

These cumulative releases include all previously released security, compliance, and quality hotfixes for the applicable release line. Customers should upgrade to the latest security patch release to maintain the current security baseline.

Extended support security patches are available to Adobe Commerce customers only, not to Magento Open Source installations.

Adobe Commerce 2.4.6 continues to receive security-only `-pN` releases from September 1, 2027, through May 31, 2028, during its security-only transitional period, rather than isolated security patches. Adobe does not provide new quality fixes for this release line during that period, including fixes for functional bugs escalated through Adobe Commerce Support.

## Isolated critical security fixes

Beginning in January 2027, Adobe will release [isolated critical security fixes](versioning-policy.md#isolated-critical-security-fix) monthly for the release lines in standard or extended support when a vulnerability has a CVSS score of 9.0 or higher. Applying them is optional, and the corresponding `-pN` release includes each fix. They do not replace upgrading to the latest `-pN` release. During the security-only transitional period, Adobe Commerce 2.4.4 and 2.4.5 receive isolated security patches instead, while 2.4.6 receives security-only `-pN` releases.

## Isolated security patches during the security-only transitional period

Beginning in January 2027, isolated security patches will be available only for Adobe Commerce 2.4.4 and 2.4.5 during their respective [security-only transitional periods](lifecycle-policy.md#security-only-transitional-period), after extended support ends.

An isolated security patch contains only the code needed to resolve one or more specific security vulnerabilities, delivered as a specific code-diff file rather than a full Composer package.

During this period, isolated security patches replace monthly `-pN` releases for the eligible release line. They are non-cumulative: each file contains only its specified fixes, and customers must apply all applicable files in the required sequence.

| Adobe Commerce release line | End of security-only transitional period |
| --- | --- |
| 2.4.4 | May 31, 2027 |
| 2.4.5 | May 31, 2027 |

The security-only transitional period is a one-time, time-limited exception after each eligible release line's extended support ends. It provides isolated security patches for Adobe Commerce 2.4.4 and 2.4.5, and security-only `-pN` releases for 2.4.6. Neither delivery method includes quality fixes during this period.

## Apply security updates

The following procedures apply beginning in January 2027, according to your release line's support status.

### Release lines in standard or extended support

1. Review the [release schedule](schedule.md), security bulletin, and release notes for your release line.

1. Upgrade to the latest monthly `-pN` release through Composer, following the [security patch upgrade instructions](../upgrade/implementation/perform-upgrade.md#example---security-patch).

1. Validate the upgrade in staging before deploying to production.

>[!NOTE]
>
>Beginning in January 2027, if you cannot immediately deploy the cumulative `-pN` release, you can optionally apply the corresponding isolated critical security fix. The same fix is included in that `-pN` release.

### Release lines in the security-only transitional period

For Adobe Commerce 2.4.6, upgrade to the latest security-only `-pN` release through Composer, following the [security patch upgrade instructions](../upgrade/implementation/perform-upgrade.md#example---security-patch). Validate the upgrade in staging before deploying to production.

The following isolated security patch instructions apply only to Adobe Commerce 2.4.4 and 2.4.5:

1. **Confirm eligibility.** Verify that your release line is within its security-only transitional period.
1. **Review the security bulletin and installation instructions.** Identify affected vulnerabilities, components, and any patch prerequisites.
1. **Confirm your baseline version.** Isolated security patches are tested exclusively against the latest security patch release—the latest `-p` version—for the applicable release line. Upgrade to that baseline before applying isolated patches.
1. **Check installed fixes.** Use the [Commerce Version Tool](../tools/commerce-version-tool/intro.md) to identify installed and missing patches. Cloud customers should also review their installed [Cloud Patches for Commerce version](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) before manually applying a fix that may already be included.
1. **Apply all applicable missing patches in sequence.** Follow the installation instructions and use the files matching your installed component versions. Applying only the newest isolated patch does not include earlier fixes.
1. **Validate and deploy.** Test in staging, deploy through your normal change process, and verify the resulting patch status.

## Frequently asked questions

The following answers explain how monthly security patch releases, isolated critical security fixes, and isolated security patches differ.

### Do supported release lines receive isolated security patches in 2027?

No. Beginning in January 2027, release lines in standard or extended support will receive monthly cumulative `-pN` security patch releases instead, plus optional isolated critical security fixes. Until then, the existing isolated security patch policy remains in effect, with releases following the [2026 calendar](schedule.md).

### How do isolated critical security fixes differ from isolated security patches?

Beginning in January 2027, isolated critical security fixes will provide optional, single-update fixes for release lines in standard or extended support, and the corresponding `-pN` release will include them. They will be released only for vulnerabilities with a CVSS score of 9.0 or higher. Under this policy, isolated security patches are only for Adobe Commerce 2.4.4 and 2.4.5 during their security-only transitional periods. These two release lines receive no new `-pN` releases. Adobe Commerce 2.4.6 receives security-only `-pN` releases during its transitional period instead.

### Does every older release line receive isolated security patches?

No. Beginning in January 2027, eligibility will be limited to Adobe Commerce 2.4.4 and 2.4.5 during their published security-only transitional periods, after each release line's extended support ends.

### Can I wait for a cumulative release instead of applying isolated security patches?

For Adobe Commerce 2.4.4 and 2.4.5, fixes are delivered through isolated security patches rather than monthly cumulative `-pN` releases during the security-only transitional period. Do not assume that a later cumulative release includes these fixes for either release line. Apply all applicable isolated security patches or upgrade to a supported release. Adobe Commerce 2.4.6 receives security-only `-pN` releases during its transitional period instead.

### Does applying isolated security patches extend my release line's lifecycle?

No. Applying patches does not change the published end date. Isolated security patch releases stop at the end of the security-only transitional period.

### Does this change eliminate emergency hotfixes?

No. Emergency hotfixes are a separate patch type governed by the [Adobe Commerce release policy](versioning-policy.md#hotfix). This change concerns the delivery of scheduled security updates.

## Related resources

- [Adobe Commerce lifecycle policy](lifecycle-policy.md)
- [Adobe Commerce release policy](versioning-policy.md)
- [Patch release schedule](schedule.md)
- [Commerce Version Tool](../tools/commerce-version-tool/intro.md)
- [Adobe Security Bulletins and Advisories](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
