---
title: Patch release schedule
description: Learn when Adobe plans to announce the release of new patches and security fixes for Adobe Commerce.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---

# Patch release schedule

Adobe continually strives to find the right balance between making product upgrades simple and predictable while delivering improvements to early adopters faster (see [versioning policy](versioning-policy.md)).

The purpose of this schedule is to provide dates for when Adobe plans to announce the release of [patches](versioning-policy.md#patch-release) for each supported release line of the core Adobe Commerce PHP application. Patch releases are opportunities to upgrade the core codebase to keep your platform secure, reliable, and performant.

>[!NOTE]
>
>To learn more about new features, cloud infrastructure, and extensibility releases, see the [Adobe Commerce Services](https://experienceleague.adobe.com/en/docs/commerce/user-guides/release-information/release-notes-all) release documentation.

In addition to the scheduled quality, security, and beta patches listed on this page, Adobe provides access to [individual patches](versioning-policy.md#individual-patch) through the [Quality Patches Tool](../tools/quality-patches-tool/usage.md). The tool allows you to apply, revert, and view general information about all individual patches that are available for the installed version of Adobe Commerce.

Adobe Commerce patch releases are released based on the following guidelines:

- **Isolated critical security fixes**—Targeted, non-cumulative fixes for Critical vulnerabilities with a CVSS score from 9.0 to 10.0, inclusive, are released monthly for release lines in standard or extended support. These fixes are also included in the corresponding cumulative Composer `-p` release. The isolated fixes apply only to the immediately preceding `-p` release for the same release line, enabling customers to remediate quickly when they cannot immediately apply the new full Composer security patch release.

- **Isolated security patch file**—Individual, non-cumulative [security patch files](versioning-policy.md#isolated-security-patch-file) are released only for Adobe Commerce 2.4.4, 2.4.5, and 2.4.6 during their respective [security-only transitional periods](lifecycle-policy.md#security-only-transitional-period). These files provide limited security fixes and do not include quality fixes. Customers must be on the latest security patch release (the latest `-p` version) for their release line, as isolated security fixes are tested exclusively against that version. Isolated security patch files are not released for release lines in standard or extended support beginning in January 2027.

- **Security patches**—Beginning in January 2027, [security patches](versioning-policy.md#security-patch-release) (`-p` releases) are released monthly for all Adobe Commerce release lines in [standard or extended support](lifecycle-policy.md). These cumulative patches include all previously released security, compliance, and quality hotfixes for the applicable release line.

- **Patch**—A full [patch](versioning-policy.md#patch-release) for the Adobe Commerce 2.4.x LTS release line (3-year support period) is released annually.

- **Alpha patches**–One [alpha patch](versioning-policy.md#alpha-patch-release) for Adobe Commerce 2.4.x LTS release line is released annually.

- **Beta patches**—One [beta patches](versioning-policy.md#beta-patch-release) for the Adobe Commerce 2.4.x LTS release line is released annually.

See the following calendars for details. The 2027 calendar shows the monthly cadence that begins in January 2027. The 2026 calendar is historical: it shows the schedule that applied during 2026, including isolated security patch files for release lines that now receive monthly `-pN` releases.

>[!BEGINTABS]

>[!TAB 2026 (historical)]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![2026 Adobe Commerce release calendar](../assets/release/release-calendar.png)

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![2027 Adobe Commerce release calendar](../assets/release/release-calendar-2027.png)

>[!ENDTABS]

>[!NOTE]
>
>Extended support patches are available only to Adobe Commerce customers on release lines in extended support. Isolated security patch files are available only to Adobe Commerce customers on release lines in the [security-only transitional period](lifecycle-policy.md#security-only-transitional-period).

## Release notification channels

Adobe notifies customers about new patch releases through the following channels:

- [Adobe Security Bulletins and Advisories](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- Email
- In-product alerts

>[!NOTE]
>
> For release dates for every minor, patch, and security release and dates for the end of regular support, see [Released versions](/help/release/versions.md).
