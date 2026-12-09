---
title: 'Overview: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.87.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
---
# Overview: [!DNL Quality Patches Tool] (QPT) v1.1.87

This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.87.

QPT v1.1.87 includes the following patches:

1. **AC-17867**: Fixes the issue where legacy [!DNL Redis], [!DNL Valkey], file, and L1/L2 cache configurations stop working after upgrading to Adobe Commerce 2.4.9.
1. **ACP2E-5167**: Fixes the issue where the Customer Grid indexer is invalidated during deployment even when its configuration hasn't changed, triggering an unnecessary full reindex.
1. **ACP2E-5252**: Fixes the issue where saving a product for a specific store view as an Admin user with limited permissions can disable the product, even though its status is configured at the global scope and wasn't changed.
1. **ACP2E-5257**: Fixes the issue where adding a product to the cart is slow for customers using shared catalogs, particularly in stores with large product catalogs or many shared catalog assignments.
1. **ACP2E-5278**: Fixes the issue where exporting large datasets for Advanced Reporting fails.
1. **ACP2E-5305**: Fixes the issue where a PHP 8.5 deprecation error appears when creating or editing a tax rate.
1. **ACP2E-5320**: Fixes the issue where a partial customer account update through the API resets customer attributes with default values, even when those attributes aren't included in the request.
1. **ACP2E-5346**: Fixes the issue where the `updateCustomerV2` GraphQL mutation takes longer to respond as a customer's saved address count increases, even when the update changes only an account field.
1. **ACP2E-5367**: Fixes the issue where guest visitors matching a customer segment cause unnecessary ***[!UICONTROL Full Page Cache]** fragmentation.
1. **ACP2E-5375**: Fixes the issue where concurrent updates to subscriptions for the same database table can fail with a database deadlock or a *trigger already exists* error.
1. **ACP2E-5379**: Fixes the issue where previewing an email template with variables generates an error.
1. **ACP2E-5390**: Fixes issues with category URL management, including outdated store-view URL paths after URL key changes, incorrect URL path updates when resetting URL keys to **[!UICONTROL Use Default Value]**, failures when moving categories in stores with a large number of URL rewrites, and missing URL path recalculations for moved categories and their subcategories.
1. **ACP2E-5326**: Fixes the issue where reverting a parent category's URL key to its default value for a store view leaves subcategory URL paths overridden, even when they match the values used for all store views, unless a subcategory has its own URL key override.
1. **ACP2E-5411**: Fixes the issue where a company user's active access tokens are unexpectedly revoked when they save their account information.
1. **ACP2E-5441**: Fixes the issue where GraphQL product prices are returned without tax when **[!UICONTROL Display Product Prices in Catalog]** and **[!UICONTROL Display Shipping Amount]** are both set to `Including Tax`.
1. **ACP2E-5457**: Fixes the issue where customers can't complete checkout for products when **[!UICONTROL Manage Stock]** is disabled during concurrent order processing.
1. **ACP2E-5477**: Fixes the issue where updating a shared catalog can result in a lock wait timeout while category permissions are processed concurrently.
1. **ACP2E-5496**: Fixes the issue where checkout displays the original shipping rate instead of the negotiated $0.00 shipping amount in the order summary for a negotiable quote.
1. **ACP2E-5498**: Fixes the issue where GraphQL requests to set billing or shipping addresses on a cart are rejected when the telephone number is omitted, even when **[!UICONTROL Show Telephone]** is set to `Optional`.
1. **ACP2E-5510**: Fixes the issue where switching an indexer from **[!UICONTROL Update on Save]** to **[!UICONTROL Update by Schedule]** fails with an error that a required change log table is missing.
1. **ACP2E-5522**: Fixes the issue where the `updateCustomerV2` GraphQL mutation doesn't save customer custom attribute values for customers on non-default websites when the `X-Adobe-Company` header is included in the request.
1. **ACP2E-5532**: Fixes the issue where GraphQL cart operations respond slowly in stores that have many customer segments and cart price rule discounts based on customer segments, and they don't update when qualifying products are added to or removed from the cart.
1. **ACP2E-3493**: Fixes the issue where expired persistent quotes aren't cleared when the `persistent_clear_expired` cron job runs.
1. **ACP2E-5547**: Fixes the issue where a catalog price rule reduces a product's price to zero when a product attribute is explicitly empty for a store view.
1. **ACP2E-5550**: Fixes the issue where configurable product variants don't receive all matching catalog price rule discounts when the rules have equal priorities.
1. **ACP2E-5240**: Fixes the issue where some inventory reservations aren't cleared when an error occurs during order placement.
1. **AC-15054**: Fixes the issue where products not assigned to the current website can still be added to the cart and purchased.

Use the menu on the left to navigate to a specific patch page.
