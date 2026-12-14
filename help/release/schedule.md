---
title: Patch release schedule
description: Learn when Adobe plans to release monthly security patches, isolated critical security fixes, and other patches for each supported Adobe Commerce release line.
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

- **Isolated critical security fixes**— Starting in January 2027, Adobe will release [isolated critical security fixes](versioning-policy.md#isolated-critical-security-fix) on a monthly cadence for release lines in standard or extended support. Adobe will issue these fixes **only in months when critical vulnerabilities with high Common Vulnerability Scoring System (CVSS) score need to be addressed**. No isolated critical security fixes will be released in months without such vulnerabilities. To help ensure that critical vulnerabilities can be remediated as promptly as possible, Adobe releases these isolated fixes in addition to the cumulative security '-p' releases. Customers can apply them promptly for interim protection while preparing to install the full cumulative security release.

- **Isolated security patch**— Beginning in January 2027, individual, non-cumulative [security patches](versioning-policy.md#isolated-security-patch) are released only for Adobe Commerce 2.4.4 and 2.4.5 during their respective [security-only transitional periods](lifecycle-policy.md#security-only-transitional-period), after extended support ends. These patches provide limited security fixes and do not include quality fixes. Customers must be on the latest security patch release (the latest `-p` version) for their release line, as isolated security patches are tested exclusively against that version.

- **Security patches**—Beginning in January 2027, [security patches](versioning-policy.md#security-patch-release) (`-p` releases) are released monthly for all Adobe Commerce release lines in [standard or extended support](lifecycle-policy.md). These cumulative patches include all previously released security, compliance, and quality hotfixes for the applicable release line. To help ensure that critical vulnerabilities can be remediated as promptly as possible, Adobe releases isolated critical security fixes in addition to the cumulative security patches if applicable.

- **Patch**—A full [patch](versioning-policy.md#patch-release) for the Adobe Commerce 2.4.x LTS release line (3-year support period) is released annually.


- **Beta patches**—One [beta patches](versioning-policy.md#beta-patch-release) for the Adobe Commerce 2.4.x LTS release line is released annually.

See the following calendars for details. Releases under the existing policy follow the 2026 calendar. No isolated security patches were released in November or December 2026. The 2027 calendar shows the monthly `-pN` cadence that begins in January 2027.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![2026 Adobe Commerce release calendar showing security patches and isolated security patches by month, with no isolated security patches released in November or December. A table with the same information follows.](../assets/release/release-calendar.png)

+++View the 2026 calendar as a table

| Release date | Release | Security patches | Isolated security patches |
| --- | --- | --- | --- |
| January | None | None | None released |
| February | None | None | None released |
| March 10 | 2.4.9-beta1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | None |
| April 14 | None | None | None released |
| May 12 | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | None |
| June 9 | None | None | None scheduled |
| July 14 | None | None | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| August 11 | None | None | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| September 8 | None | None | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| October 13 | 2.4.10-alpha | None | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| November 10 | None | None | No isolated security patches released. |
| December 8 | None | None | No isolated security patches released. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![2027 Adobe Commerce release calendar showing monthly security patches, optional isolated critical security fixes, and isolated security patches for 2.4.4 and 2.4.5. A table with the same information follows.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>Adobe Commerce `2.4.6-p24` in September and `2.4.6-p25` in October are security-only releases and do not provide new quality fixes. The 2.4.6 security-only transitional period runs from September 1, 2027, through May 31, 2028.

+++View the 2027 calendar as a table

Isolated critical security fixes may be released when applicable for release lines in standard or extended support.

| Release date | Release | Security patches | Isolated security patches | Isolated critical security fixes |
| --- | --- | --- | --- | --- |
| January 12 | None | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 | If applicable |
| February 8 | None | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 | If applicable |
| March 9 | None | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 | If applicable |
| April 13 | 2.4.10-beta1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 | If applicable |
| May 11 | None | 2.4.9-p5, 2.4.8-p10, 2.4.7-p15, 2.4.6-p20 | 2.4.5, 2.4.4 | If applicable |
| June 8 | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | None | If applicable |
| July 13 | None | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | None | If applicable |
| August 10 | None | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | None | If applicable |
| September 14 | None | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | None | If applicable |
| October 12 | None | 2.4.10-p4, 2.4.9-p10, 2.4.8-p15, 2.4.7-p20, 2.4.6-p25 | None | If applicable |
| November 9 | None | None | None | If applicable |
| December 14 | None | None | None | If applicable |

+++

>[!ENDTABS]

>[!NOTE]
>
>Extended support patches are available only to Adobe Commerce customers on release lines in extended support. Beginning in January 2027, isolated security patches will be available only to Adobe Commerce customers on release lines in the [security-only transitional period](lifecycle-policy.md#security-only-transitional-period).

## Release notification channels

Adobe notifies customers about new patch releases through the following channels:

- [Adobe Security Bulletins and Advisories](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- Email
- In-product alerts

>[!NOTE]
>
> For release dates for every minor, patch, and security release and dates for the end of regular support, see [Released versions](/help/release/versions.md).
