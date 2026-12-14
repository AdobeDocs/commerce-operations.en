---
title: Installation and usage
description: Learn how to use the Quality Patches Tool to review, apply, revert, and manage quality patches for Adobe Commerce.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
---
# Installation and usage

The [[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT) provides a curated collection of quality fixes developed by Adobe and the Magento Open Source community. Use QPT to review, apply, revert, and manage patches for your Adobe Commerce or Magento Open Source installation.

QPT complements the regular Adobe Commerce release cycle by distributing a focused set of fixes selected for broad impact across the merchant base outside of scheduled product releases. Individual bug fixes might not be available through QPT, and patch availability varies by Adobe Commerce version. If a patch is unavailable, it does not necessarily indicate that the issue is unsupported.

QPT is intended for targeted issue resolution, not ongoing maintenance. For a long-term quality fix strategy, upgrade to the latest supported version of Adobe Commerce. QPT patches address quality issues and do not replace required security updates. Before applying a patch, keep your installation current with the applicable security patch release and follow the [Adobe Commerce security patching policy](/help/release/security-patching-policy.md).

QPT does not replace Adobe Commerce upgrades, security update procedures, or custom development.

Watch the [technical video](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html) to learn how to use the Quality Patches Tool.

>[!INFO]
>
>See [Apply individual patches](#apply-individual-patches) for instructions about applying patches to your Adobe Commerce projects.
>See [[!DNL Quality Patches Tool]: Search for patches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html) to view released patches and their supported Adobe Commerce versions.

>[!WARNING]
>
>Applying a large number of patches can increase codebase complexity and make future upgrades more difficult. When possible, upgrade to a supported Adobe Commerce release instead of relying on numerous individual patches.

## Install

For Adobe Commerce on cloud infrastructure, the `magento/quality-patches` package is included in the ECE-Tools package. For on-premises deployments and Magento Open Source, add the package to your project.

Before installing the package on an on-premises deployment or Magento Open Source project, install either [[!DNL Git]](https://github.com/git-guides/install-git) or [Patch](https://man7.org/linux/man-pages/man1/patch.1.html). Then add the `magento/quality-patches` Composer package to `composer.json`:

```shell
composer require magento/quality-patches
```

## View individual patches

To view the patches available for your Adobe Commerce version:

```shell
./vendor/bin/magento-patches status
```

Example output:

| Id | Title | Type | Status | Details |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | FPC is getting disabled during deployments  | Optional |Not applied | Affected components:<br> - magento/module-page-cache |
| MCLOUD-5650 | Hold deployment config after reading from file | Optional | Not applied | Affected components:<br> - magento/framework |
| MCLOUD-5684 | Pagination Not working - product_list_limit=all | Optional | Not applied | Affected components: - magento/module-elasticsearch |
| MCLOUD-5837  | Fix load balancer issue | Deprecated | Applied |Recommended replacement: MC-1 <br> Affected components: - magento/framework |
| BUNDLE-2554  | Set Payment info bug | Optional |  Not applied|  Affected components: <br>- amzn/amazon-pay-module |
| MC-1    | Fixes issue 1 | Optional | Applied |  Affected components: <br> - magento/module-cms |
| MC-2  | Fixes issue 2  | Optional | Not applied |  Affected components: <br> - magento/module-cms |
| MC-3  | Fixes issue 3  | Optional  | Not applied | Required patches:<br> - MC-2 <br>Affected components: <br>- magento/module-cms |
|  MC-3-V2   | Updated fix for issue 3, replaces MC-3 patch  | Optional | N/A  | Affected components:  <br>- magento/module-cms  |

Adobe Commerce 2.3.5.

Available patches are determined by:
- The installed Adobe Commerce version.
- The installed QPT version.
- Patch compatibility requirements.

### Patch types

| Type | Description |
|--- |--- |
| Optional | All patches from the [!DNL Quality Patches Tool] and the [Commerce on Cloud Infrastructure Guide > Apply patches](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html) package are optional for Adobe Commerce installations. |
| Deprecated | A patch that is no longer recommended for use and has typically been replaced by an alternative patch. If you have applied the patch, we recommend that you revert it. After the patch is reverted, it is removed from the status table. |

### Patch status

| Status | Description |
|--- |--- |
| Applied | The patch has been applied. |
| Not applied | The patch has not been applied. |
| N/A | The patch status cannot be determined due to conflicts. |

### Patch details

| Detail | Description |
|--- |--- |
| Affected components | The Adobe Commerce modules affected by the issue. |
| Required patches | Patches that must be applied before the selected patch can function correctly. |
| Recommended replacement | A patch that is a recommended replacement for a deprecated patch. |

## Apply individual patches {#apply-individual-patches}

>[!WARNING]
>
>Test patches in a development or staging environment before deploying to production. Create a backup before applying patches. See [Back up and roll back the file system, media, and database](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html).

Before applying a patch, review the patch description to determine whether the issue affects your environment.

To apply a single patch, run the following command where `ACP2E-XXXX` is the patch ID specified in the status table:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

You can also apply multiple patches by separating patch IDs with spaces:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

After applying a patch, clean the cache before validating the changes:

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>After upgrading to a new Adobe Commerce version, reapply any patches that are not included in that version. See [Re-apply patches after an upgrade](#re-apply-patches-after-an-upgrade). Before upgrading, Adobe recommends maintaining a record of the patches applied to your project. This record can help you identify any patches that may need to be reapplied after the upgrade.

## Revert individual patches

>[!WARNING]
>
>Test patch reversion in a development or staging environment before deploying to production. Create a backup before reverting patches. See [Back up and roll back the file system, media, and database](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html).

To revert a single patch, run the following command where `ACP2E-XXXX` is the patch ID specified in the status table:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

To revert multiple patches:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

To revert all applied patches:

```shell
./vendor/bin/magento-patches revert --all
```

After reverting patches, clean the cache before validating the changes:

```shell
./bin/magento cache:clean
```

## Update QPT

Adobe periodically releases new individual patches. To access newly released patches, update the [!DNL Quality Patches Tool] to the latest version:

```shell
composer update magento/quality-patches
```

To view newly available patches, run:

>[!TIP]
>
>Patches added in the latest release are displayed at the bottom of the table.

```shell
./vendor/bin/magento-patches status
```

## Re-apply patches after an upgrade {#re-apply-patches-after-an-upgrade}

After upgrading Adobe Commerce, reapply any patches that are not included in the upgraded version.

1. Update the [!DNL Quality Patches Tool]:

   ```shell
   composer update magento/quality-patches
   ```

1. Review the record of previously applied patches that you maintained before the upgrade. See the recommendation in [Apply individual patches](#apply-individual-patches).

1. Apply any patches that are still required:

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   Applying patches individually can make validation and troubleshooting easier.

1. Clean the cache:

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >When you run the `status` command, the patches that were included in the new version are no longer displayed in the table of available patches.

## Logging

The [!DNL Quality Patches Tool] records all operations in the `<Commerce_root>/var/log/patch.log` file.
