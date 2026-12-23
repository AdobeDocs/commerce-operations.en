---
title: 'ACSD-62971: Stock sources import with non-numeric quantity values results in the quantity being set to 0'
description: Apply the ACSD-62971 patch to fix the Adobe Commerce issue where importing stock sources with non-numeric values in the 'quantity' column results in the quantity being set to 0.
feature: Data Import/Export, Inventory
role: Admin, Developer
exl-id: ece23153-4932-4ac5-b46e-49327a8e84a1
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 601e4abe-d9bf-58de-a779-32ed6794dcbe
    internal-label: Data Import/Export
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
---
# ACSD-62971: Stock sources import with non-numeric quantity values results in the quantity being set to 0

The ACSD-62971 patch fixes the issue where importing stock sources with non-numeric values in the 'quantity' column results in the quantity being set to 0. This patch is available when the [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.56 is installed. The patch ID is ACSD-62971. Please note that the issue was is scheduled to be fixed in Adobe Commerce 2.4.8.

## Affected products and versions

**The patch is created for Adobe Commerce version:**

* Adobe Commerce (all deployment methods) 2.4.7

**Compatible with Adobe Commerce versions:**

* Adobe Commerce (all deployment methods) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Issue

Fixes the issue where importing stock sources with non-numeric values in the **[!UICONTROL Quantity]** column results in the quantity being set to 0.

<u>Steps to reproduce</u>:

1. Create **[!UICONTROL Simple Product]** with qty=100
1. Do a **[!UICONTROL Stock Sources]** import using the file which has an incorrect quantity ("abc")

    ```table
    source_code    sku    status    quantity
      default     simple    1         abc
    ```

1. Check the quantity after the import.

<u>Expected results</u>:
The import data validation should fail.

<u>Actual results</u>:
The quantity of simple product has become 0, and the product is updated as [!UICONTROL Out of Stock].

## Apply the patch

To apply individual patches, use the following links depending on your deployment method:

* Adobe Commerce or Magento Open Source on-premises: [[!DNL Quality Patches Tool] > Usage](/help/tools/quality-patches-tool/usage.md) in the [!DNL Quality Patches Tool] guide.
* Adobe Commerce on cloud infrastructure: [Upgrades and Patches > Apply Patches](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) in the Commerce on Cloud Infrastructure guide.

## Related reading

To learn more about [!DNL Quality Patches Tool], refer to:

* [[!DNL Quality Patches Tool]: A self-service tool for quality patches](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) in the Tools guide.
