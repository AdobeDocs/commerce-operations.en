---
title: 'Overview: [!DNL Quality Patches Tool] (QPT) v1.1.84'
description: This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.84.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T15:05:17.219Z'
TQID: 'https://experienceleague.adobe.com/MxaHYFhQIXXxzf-kUp4BgJ9hYunfk4I9FoPGPG3-rrQ'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# Overview: [!DNL Quality Patches Tool] (QPT) v1.1.84

This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.84.

QPT v1.1.84 includes the following patches:

1. **[ACP2E-5005](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5005.md)**: Fixes the issue where the quantity of a bundle product option in a negotiable quote reverts to its previous value when the bundle product is reconfigured in the Admin, and the quantity is edited.
1. **[ACP2E-4913](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-4913.md)**: Fixes the issue where shipping and invoicing operations fail due to a deadlock.
1. **[ACP2E-5009](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5009.md)**: Fixes the issue where data migration from Magento Open Source to Adobe Commerce doesn't correctly migrate category scheduled design changes and product **[!UICONTROL Special Price]** scheduled updates, causing some scheduled updates to be missing or skipped during migration, and improves migration performance.
1. **[ACP2E-5017](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5017.md)**: Fixes the issue where querying the customer `role` through GraphQL returns *Internal server error* when the customer isn't assigned to a company.
1. **[ACP2E-5029](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5029.md)**: Fixes the issue where changes to Catalog Price Rules don't appear in **[!DNL Live Search]** until a manual resynchronization is performed.
1. **[ACP2E-5027](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5027.md)**: Fixes the issue where indexers remain stuck in a loop and reindexing doesn't complete when file locking is enabled.
1. **[ACP2E-5041](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5041.md)**: Fixes the issue where saving a product during a scheduled update causes the storefront to show the regular price instead of the **[!UICONTROL Special Price]** after the update ends.
1. **[ACP2E-5009](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5009.md)**: Fixes the issue where data migration from Magento Open Source to Adobe Commerce doesn't correctly migrate category scheduled design changes and product **[!UICONTROL Special Price]** scheduled updates, causing some scheduled updates to be missing or skipped during migration, and improves migration performance.
1. **[ACP2E-5017](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5017.md)**: Fixes the issue where querying the customer `role` through GraphQL returns *Internal server error* when the customer isn't assigned to a company.
1. **[ACP2E-5027](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5027.md)**: Fixes the issue where indexers remain stuck in a loop and reindexing doesn't complete when file locking is enabled.
1. **[ACP2E-5041](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5041.md)**: Fixes the issue where saving a product during a scheduled update causes the storefront to show the regular price instead of the **[!UICONTROL Special Price]** after the update ends.
1. **[ACP2E-5183](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5183.md)**: Fixes the issue where static content deployment fails on PHP 8.5 while compiling a `LESS` file that uses the `@magento_import` directive.
1. **[ACP2E-5059](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5059.md)**: Fixes the issue where customers receive duplicate order confirmation emails for the same order.
1. **[ACP2E-5122](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5122.md)**: Fixes the issue where handled errors from GraphQL requests for the shopping cart are incorrectly recorded in exception logs as application errors.
1. **[ACP2E-5143](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5143.md)**: Fixes the issue where the GraphQL `route` query renders full CMS page content when only routing metadata is requested, increasing database queries for CMS pages that contain Page Builder widgets.
1. **[ACP2E-5242](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5242.md)**: Fixes the issue where checking product availability while adding items to the cart displays an error indicating that the website can't be found.
1. **[ACP2E-5263](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5263.md)**: Fixes the issue where exporting products to a CSV file can stop before all products are included, resulting in an incomplete file.
1. **[ACP2E-5034](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5034.md)**: Fixes the issue where negotiable quote management incorrectly resets totals to *zero* when recalculating a quote after selecting a shipping method, discards updates to bundle product option quantities made through the **[!UICONTROL Configure]** action in the Admin, and doesn't correctly reflect item-level discounts applied to dynamic price bundle products in quote subtotals.
1. **[AC-15494](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/ac-15494.md)**: Fixes the issue where the products query returns product names with HTML-escaped special characters instead of their original characters.
1. **[ACP2E-4741](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-4741.md)**: Fixes the issue where a product disappears from the Storefront after a product linked to it as a [!UICONTROL Related Product], [!UICONTROL Up-Sell], or Cross-Sell is saved while a non-default stock and source are in use.
1. **[ACP2E-5127](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5127.md)**: Fixes the issue where editing a company account in the Admin with a non-default locale resets its **[!UICONTROL Credit Limit]** to *0*.
1. **[ACP2E-5079](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-84/acp2e-5079.md)**: Fixes the issue where evaluating a customer segment assigned to multiple websites returns matching customers only from the first website when customer accounts are shared globally.

Use the menu on the left to navigate to a specific patch page.
