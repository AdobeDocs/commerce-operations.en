---
title: Software lifecycle policy
description: Learn about key dates for end of software support for Adobe Commerce releases.
exl-id: 9ee4ecc8-d893-412a-a605-5a8606a1b9a9
nudge: true
last-update: 2026-09-18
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

# Adobe Commerce lifecycle policy

To streamline the Adobe Commerce lifecycle policy and support the mission-critical needs of customers, Adobe offers a three-year standard support window from the General Availability (GA) date for each version and releases quality fixes during this period. For dates and details on the end of software support for each release, see the [End of support dates](#end-of-support-dates) table.

Adobe does not provide security and quality fixes for third-party services and software dependencies (such as PHP and MySQL) that may reach end of life while customers are in the three-year or extended support period for Adobe Commerce. See the [system requirements](../installation/system-requirements.md) for a full list of tested and supported third-party technologies.

## Standard support

The standard three-year support period from the General Availability (GA) date. Standard support includes quality fixes, security patches, and full Adobe Commerce on-call support.

- **Quality fixes** – Customers can access quality fixes by contacting [Adobe Commerce Support](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) or through the self-serve [[!DNL Quality Patches Tool]](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html).

- **Security fixes** – Adobe provides security fixes through cumulative [security patches](versioning-policy.md#security-patch-release) for the three-year support period. Beginning in January 2027, Adobe also provides monthly, non-cumulative [isolated critical security fixes](security-patching-policy.md#monthly-isolated-critical-security-fixes) for Critical vulnerabilities with CVSS scores from 9.0 to 10.0, inclusive. These fixes are also included in the corresponding cumulative Composer `-p` release and apply only to the immediately preceding `-p` release for the same release line.

- **Hotfixes** – For critical security issues, such as zero-day vulnerabilities, Adobe provides [hotfixes](https://support.magento.com/hc/en-us/sections/360003869892-Known-issues-patches-attached-) for all customers on a supported version, even if they are not on the latest patch or security patch release. Note that a hotfix is not comprehensive and does not address all security issues that would be resolved by upgrading to the latest release.

## Extended support

Adobe encourages customers to upgrade as soon as possible. However, to provide greater flexibility to align with upgrade plans and business needs, Adobe offers up to one year of additional support at no additional cost for Adobe Commerce customers on versions 2.4.6 through 2.4.9. The support extension includes quality and security patches for the core application. Extended support for Adobe Commerce 2.4.4 and 2.4.5 versions ends in April and August 2026 as planned.

Beginning in January 2027, extended support includes monthly cumulative Composer `-p` releases and monthly, non-cumulative [isolated critical security fixes](security-patching-policy.md#monthly-isolated-critical-security-fixes) for vulnerabilities with CVSS scores from 9.0 to 10.0, inclusive. The same critical fixes are included in the corresponding cumulative release; the isolated critical fixes apply only to the immediately preceding `-p` release for the same release line.

The existing isolated security patch file category is discontinued for standard and extended support beginning in January 2027. The new isolated critical security fixes are a separate category, not a continuation of that program. Existing isolated security patch files remain available only during the security-only transitional period described below.

>[!NOTE]
>
>Adobe is introducing an enforced version upgrade policy for Adobe Commerce on Cloud to help every customer stay on a secure, supported platform. Starting **June 1, 2027**, Adobe will no longer maintain Cloud environments running unsupported Commerce versions and will be forced to take appropriate action to guarantee security of the Adobe Commerce platform and its customers. This includes suspending traffic to the affected infrastructure. As a result, your ecommerce storefront will go offline. If you run on Cloud, you must move to a supported Adobe Commerce version or migrate to [!DNL Adobe Commerce as a Cloud Service] before the published [end of extended support](lifecycle-policy.md#end-of-support-dates) date for your release line. If you are on version 2.4.4 through 2.4.9, see the [Security and Compliance Notice](security-enforcement-policy.md) for the specific actions and deadlines that apply to your environment.

## Security-only transitional period

A one-time, time-limited transitional period available only for versions 2.4.4, 2.4.5, and 2.4.6 after their extended support ends. The security-only transitional period provides limited isolated security fixes only (no quality fixes).

During this period:

- Adobe releases isolated security patch files only. It does not release new `-pN` versions.
- Adobe does not provide quality fixes, [!DNL Quality Patches Tool] patches, or engineering assistance through Adobe Commerce Support.
- PCI compliance is not guaranteed. See [PHP end of life and PCI compliance](#php-end-of-life-and-pci-compliance).
- Isolated security patch files are available to Adobe Commerce customers only, not Magento Open Source.

>[!IMPORTANT]
>
>The security-only transitional period is a one-time exception. It will not be extended beyond the published dates. Treat the security-only period as migration time, not as a long-term support tier. Contact your account team if you'd like help building a migration plan.

## End of support dates

The following table shows the full lifecycle for each Adobe Commerce version, including the new version upgrade enforcement dates for Adobe Commerce on Cloud environments.

{{$include /help/_includes/templated/release/end-of-support-dates.md}}

## Support timeline

The support timeline maps support periods quarter by quarter for each Adobe Commerce release line. Use the tables provided earlier in this topic for exact end dates.

<table style="table-layout:auto">
<thead>
  <tr>
    <th colspan="1"></th>
    <th colspan="4">2022</th>
    <th colspan="4">2023</th>
    <th colspan="4">2024</th>
    <th colspan="4">2025</th>
    <th colspan="4">2026</th>
    <th colspan="4">2027</th>
    <th colspan="4">2028</th>
    <th colspan="4">2029</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Commerce</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
    <td>Q1</td>
    <td>Q2</td>
    <td>Q3</td>
    <td>Q4</td>
  </tr>
  <tr>
    <td>2.4.4</td>
    <td></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="4" style="background-color:#FFBF00"></td>
    <td colspan="10"></td>
  </tr>
  <tr>
    <td>2.4.5</td>
    <td colspan="2"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="3" style="background-color:#FFBF00"></td>
    <td colspan="10"></td>
  </tr>
  <tr>
    <td>2.4.6</td>
    <td colspan="4"></td>
    <td colspan="15" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="3" style="background-color:#FFBF00"></td>
    <td colspan="6"></td>
  </tr>
  <tr>
    <td>2.4.7</td>
    <td colspan="9"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="6"></td>
  </tr>
  <tr>
    <td>2.4.8</td>
    <td colspan="13"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="2" style="background-color:#ffd700;"></td>
    <td colspan="4"></td>
  </tr>
  <tr>
    <td>2.4.9</td>
    <td colspan="17"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="2" style="background-color:#ffd700;"></td>
  </tr>
</tbody>
</table>

**Key**

<table style="table-layout:auto">
 <tbody>
  <tr>
   <td style="background-color:#67ac68;"></td>
   <td>Standard support</td>
  </tr>
  <tr>
   <td style="background-color:#ffd700;"></td>
   <td>Extended support</td>
  </tr>
    <tr>
   <td style="background-color:#FFBF00;">&nbsp;</td>
   <td>Extended security fixes</td>
  </tr>
 </tbody>
</table>

## Platform dependencies

Staying on a supported Commerce release also requires supported platform dependencies. Adobe does not provide security and quality fixes for third-party services and software dependencies — such as MariaDB, OpenSearch, Redis, Valkey, RabbitMQ, and others — that may reach end of life while you are on the three-year or extended support period for Adobe Commerce. See [Shared responsibility security and operational model](../security-and-compliance/shared-responsibility.md) for details.

You are responsible for maintaining all third-party dependencies and platform services on versions that are actively supported. See [System requirements](../installation/system-requirements.md) for the full list of tested and supported third-party technologies.

>[!IMPORTANT]
>
>Running unsupported dependency versions may result in a security vulnerability on your Cloud instance that Adobe is unable to resolve. In such cases, Adobe will be forced to take appropriate action to maintain the security of the Adobe Commerce platform and its customers. This includes suspending traffic to the affected infrastructure. As a result, your ecommerce storefront will go offline.
>
>If an environment continues to remain non-compliant following traffic suspension, Adobe may terminate cloud services, initiating the decommissioning process. As a result of decommissioning, all data and assets within the hosted ecommerce environment, including all instances, environments, and branches, will be permanently deleted and cannot be restored. See the [Required actions and deadlines to secure Commerce environments](security-enforcement-policy.md) for how these upgrades are scheduled and the support available to you throughout the process.

## PHP end of life and PCI compliance

You are responsible for monitoring the support status of PHP versions used in your environments.

The following PHP versions used by older Commerce release lines have reached or will reach end of life, which has direct implications for PCI compliance.

| PHP version | End of life date | Affected Commerce versions | PCI compliance impact |
| ------------- | ------------------ | ---------------------------- | ------------------------ |
| PHP 8.1 | December 31, 2025 | 2.4.4, 2.4.5, and 2.4.6 (where PHP 8.1 is used) | PCI compliance at risk — running PHP 8.1 past its end-of-life date means security vulnerabilities in PHP may not receive fixes, which puts PCI compliance at risk. Assess compliance status and prioritize upgrading. |
| PHP 8.2 | December 31, 2026 | 2.4.6 (where PHP 8.2 is used) | PCI compliance at risk from end of 2026 — plan upgrade or migration before the end of 2026 to maintain PCI compliance. |

{style="table-layout:auto"}

>[!IMPORTANT]
>
>**PCI compliance notice:** PCI compliance is the merchant's responsibility to assess. Adobe strongly recommends that merchants on affected versions consult with their qualified security assessor and prioritize moving to a supported Commerce version and a supported PHP version as soon as possible. For PHP support timelines, see [PHP supported versions](https://www.php.net/supported-versions.php) and [PHP end of life](https://www.php.net/eol.php).

## Upgrade and migration options

If you are on a version approaching or past its end of support dates, take action now. Remaining on an unsupported version puts your store at risk of security vulnerabilities, compliance issues, and loss of support. Adobe provides the following paths to move to a supported release.

### Recommended path: migrate to Adobe Commerce as a Cloud Service

[!DNL Adobe Commerce as a Cloud Service] is Adobe's next-generation hosted commerce platform and Adobe's recommended long-term destination for all Adobe Commerce on Cloud customers.

- Adobe manages all infrastructure, patching, and upgrades automatically.
- You are always on supported, compliant infrastructure — the end-of-life situation does not recur.
- You get access to Adobe's latest capabilities: AI-powered merchandising, composable storefront architecture, and native Adobe Experience Cloud integrations.
- You eliminate recurring upgrade cycles.

Contact your Adobe account team to begin a migration assessment. See [Adobe Commerce as a Cloud Service](https://experienceleague.adobe.com/en/docs/commerce/cloud-service/overview) for product overview.

### Alternative path: upgrade to a supported Adobe Commerce on cloud or on-premises release

If you cannot migrate to [!DNL Adobe Commerce as a Cloud Service] immediately, you can upgrade to the latest currently supported Adobe Commerce on Cloud release. This moves you to a fully supported, modern infrastructure stack while preserving your existing Commerce on Cloud deployment model.

Note that this path does not eliminate future upgrade obligations. Customers with Adobe Commerce on Cloud deployments must continue upgrading as release lines reach their version upgrade enforcement dates.

<!-- Last updated from includes: 2026-09-17 14:58:18 -->
