---
title: 'Overview: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.87.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# Overview: [!DNL Quality Patches Tool] (QPT) v1.1.87

This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.87.

QPT v1.1.87 includes the following patches:

1. **AC-17867**: Fixes the issue where legacy [!DNL Redis], [!DNL Valkey], file, and L1/L2 cache configurations stop working after upgrading to Adobe Commerce 2.4.9.
1. **ACP2E-5167**: Fixes the issue where the [!DNL Customer Grid] indexer is invalidated during deployment even when its configuration hasn't changed, triggering an unnecessary full reindex.
1. **ACP2E-5252**: Fixes the issue where saving a product for a specific store view as an Admin user with limited permissions can disable the product, even though its status is configured at the global scope and wasn't changed.
1. **ACP2E-5257**: Fixes the issue where adding a product to the cart is slow for customers using shared catalogs, particularly in stores with large product catalogs or many shared catalog assignments.
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**: Fixes the issue where exporting large datasets for Advanced Reporting fails.
1. **ACP2E-5305**: Fixes the issue where a PHP 8.5 deprecation error appears when creating or editing a tax rate.
1. **ACP2E-5320**: Fixes the issue where a partial customer account update through the API resets customer attributes with default values, even when those attributes aren't included in the request.
1. **ACP2E-5346**: Fixes the issue where the `updateCustomerV2` GraphQL mutation takes longer to respond as a customer's saved address count increases, even when the update changes only an account field.
1. **ACP2E-5367**: Fixes the issue where guest visitors matching a customer segment cause unnecessary **[!UICONTROL Full Page Cache]** fragmentation.
1. **ACP2E-5375**: Fixes the issue where concurrent updates to subscriptions for the same database table can fail with a database deadlock or a *trigger already exists* error.
1. **ACP2E-5379**: Fixes the issue where previewing an email template with variables generates an error.
1. **ACP2E-5390**: Fixes issues with category URL management, including outdated store-view URL paths after URL key changes, incorrect URL path updates when resetting URL keys to **[!UICONTROL Use Default Value]**, failures when moving categories in stores with a large number of URL rewrites, and missing URL path recalculations for moved categories and their subcategories.
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**: Fixes the issue where the [!DNL Customer Grid] indexer is invalidated during deployment even when its configuration hasn't changed, triggering an unnecessary full reindex.
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**: Fixes the issue where saving a product for a specific store view as an Admin user with limited permissions can disable the product, even though its status is configured at the **[!UICONTROL Global]** scope and wasn't changed.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**: Fixes the issue where adding a product to the cart is slow for customers using Shared Catalogs, particularly in stores with large product catalogs or many Shared Catalog assignments.
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**: Fixes the issue where concurrent updates to subscriptions for the same database table can fail with a database deadlock or a "trigger already exists" error.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**: Fixes the issue where the updateCustomerV2 GraphQL mutation takes longer to respond as a customer's saved address count increases, even when the update changes only an account field.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**: Fixes the issue where a PHP 8.5 deprecation error appears when creating or editing a tax rate.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: Fixes the issue where a partial customer account update through the API resets customer attributes with default values, even when those attributes aren't included in the request.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**: Fixes an issue where guest visitors matching a Customer Segment caused unnecessary Full Page Cache fragmentation.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**: Fixes the issue where previewing an email template with variables generates an error.
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**: Fixes issues with category URL management, including outdated store-view URL paths after URL key changes, incorrect URL path updates when resetting URL keys to **[!UICONTROL Use Default Value]**, failures when moving categories in stores with a large number of URL rewrites, and missing URL path recalculations for moved categories and their subcategories.
1. **ACP2E-5326**: Fixes the issue where reverting a parent category's URL key to its default value for a store view leaves subcategory URL paths overridden, even when they match the values used for all store views, unless a subcategory has its own URL key override.
1. **ACP2E-5411**: Fixes the issue where a company user's active access tokens are unexpectedly revoked when they save their account information.
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**: Fixes the issue where GraphQL product prices are returned without tax when **[!UICONTROL Display Product Prices in Catalog]** and **[!UICONTROL Display Shipping Amount]** are both set to `Including Tax`.
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**: Fixes the issue where updating a Shared Catalog can result in a lock wait timeout while category permissions are processed concurrently.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**: Fixes the issue where customers can't complete checkout for products when **[!UICONTROL Manage Stock]** is disabled during concurrent order processing.
1. **ACP2E-5496**: Fixes the issue where checkout displays the original shipping rate instead of the negotiated $0.00 shipping amount in the order summary for a negotiable quote.
1. **ACP2E-5498**: Fixes the issue where GraphQL requests to set billing or shipping addresses on a cart are rejected when the telephone number is omitted, even when **[!UICONTROL Show Telephone]** is set to `Optional`.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**: Fixes the issue where switching an indexer from **[!UICONTROL Update on Save]** to **[!UICONTROL Update by Schedule]** fails with an error that a required change log table is missing.
1. **ACP2E-5522**: Fixes the issue where the `updateCustomerV2` GraphQL mutation doesn't save customer custom attribute values for customers on non-default websites when the `X-Adobe-Company` header is included in the request.
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**: Fixes the issue where GraphQL cart operations respond slowly in stores that have many customer segments and cart price rule discounts based on customer segments, and they don't update when qualifying products are added to or removed from the cart.
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**: Fixes the issue where expired persistent quotes aren't cleared when the `persistent_clear_expired` cron job runs.
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**: Fixes the issue where a catalog price rule reduces a product's price to zero when a product attribute is explicitly empty for a Store View.
1. **ACP2E-5550**: Fixes the issue where configurable product variants don't receive all matching catalog price rule discounts when the rules have equal priorities.
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**: Fixes the issue where some inventory reservations aren't cleared when an error occurs during order placement.
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**: Fixes the issue where products not assigned to the current website can still be added to the cart and purchased.

Use the menu on the left to navigate to a specific patch page.
