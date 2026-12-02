---
title: 'Overview: [!DNL Quality Patches Tool] (QPT) v1.1.86'
description: This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.86.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
---
# Overview: [!DNL Quality Patches Tool] (QPT) v1.1.86

This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.86.

QPT v1.1.86 includes the following patches:


1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**: Fixes the issue where refreshing the page while creating an order in the Admin adds the same SKU multiple times.
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**: Fixes the issue where viewing or editing **[!UICONTROL Category Permissions]** for a category with many permissions can cause the browser to become unresponsive.
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**: Fixes the issue where viewing or saving an RMA in the Admin doesn't display the RMA number in the **[!UICONTROL Action Logs]** report.
1. **ACP2E-5057**: Fixes the issue where [!DNL GraphQL] queries for bundle products return global bundle option prices instead of website-specific prices when **[!UICONTROL Catalog Price Scope]** is set to **[!UICONTROL Website]**.
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**: Fixes the issue where the stock unavailability message isn't always displayed on the product page when the shopper's cart already contains the full available quantity.
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**: Fixes the issue where a category merchandising rule can't combine AND conditions with a condition that matches any of several values.
1. **ACP2E-5094**: Fixes the issue where page loads are significantly slower when a `MAGENTO_DC_*` environment variable is set.
1. **ACP2E-5118**: Fixes the issue where the [!DNL Page Builder] preview does not render when the **[!UICONTROL Translations]** cache is disabled.
1. **ACP2E-5134**: Fixes the issue where removing a bundle's component product from a company’s [!UICONTROL Shared Catalog] leaves the bundle product in the shopping cart, causing an error in the cart and during checkout.
1. **ACP2E-5146**: Fixes the issue where an Admin user restricted to specific websites cannot delete customers when a customer on another website has the same ID as the Admin user.
1. **ACP2E-5176**: Fixes the issue where ecommerce events sent to [!DNL Google Analytics 4] through [!DNL Google Tag Manager] use the [!DNL Universal Analytics] format and omit several checkout events.
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**: Fixes the issue where moving a category in the category tree displays the error "There was a category move error" or takes several minutes to complete when the store has many URL rewrites.
1. **ACP2E-4191**: Fixes the issue where certain REST API requests enter an infinite loop when the **[!UICONTROL EAV types and attributes]** cache is disabled.
1. **ACP2E-4973**: Fixes the issue where switching from **[!UICONTROL In-Store Delivery]** to another delivery method does not clear the associated store address from the cart.
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**: Fixes the issue where an Admin user restricted to specific websites cannot delete customers when a customer on another website has the same ID as the Admin user.
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**: Fixes the issue where removing a product included in a bundle from a company's Shared Catalog leaves the bundle product in the shopping cart and causes an error in the cart and during checkout.
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**: Fixes the issue where the [!DNL Page Builder] preview doesn't render when the **[!UICONTROL Translations]** cache is disabled.
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**: Fixes the issue where ecommerce events sent to Google Analytics 4 through Google Tag Manager use the Universal Analytics format and omit several checkout events.
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**: Fixes the issue where certain REST API requests enter an infinite loop when the EAV types and attributes cache is disabled.
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**: Fixes the issue where switching from **[!UICONTROL In-Store Delivery]** to another delivery method doesn't clear the associated store address from the cart.
1. **ACP2E-5221**: Fixes the issue where the **[!UICONTROL Catalog Product Permissions]** indexer takes significantly longer when **[!UICONTROL Quick Order]** is enabled in installations with many stores and customer groups.
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**: Fixes the issue where Admin users without the **[!UICONTROL Edit Product Status]** permission see the *null as array offset* deprecation error when opening the **[!UICONTROL Add Product]** page on PHP 8.5.
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**: Fixes the issue where a newly registered customer who uses the same address for shipping and billing on their first order sees that address listed twice during their next checkout.
1. **ACP2E-5254**: Fixes the issue where products added to a requisition list do not appear when a customer opens the list until the cache is cleared.
1. **ACP2E-5268**: Fixes the issue where creating a configurable product fails when **[!UICONTROL Enable Frontend Resize]** is set to **[!UICONTROL No]**.
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**: Fixes the issue where customers encounter an error when signing in while **[!UICONTROL Category Permissions]** is enabled.
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**: Fixes the issue where product import processing throws the error *Warning: Undefined array key "apply_to"* when many product import operations are created.
1. **ACP2E-5295**: Fixes the issue where parallel product price reindexing fails with the error `Fail in child process` when run after the **[!UICONTROL Inventory]** indexer in the same process.
1. **ACP2E-5298**: Fixes the issue where Admin users with view-only access to cart price rules can generate or delete coupon codes.
1. **ACP2E-5333**: Fixes the issue where refreshing a customer segment with a **[!UICONTROL Total Number of Orders]** condition that uses the **[!UICONTROL is not]** operator and a value of one or more fails with the error `Unknown operator specified`.
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**: Fixes the issue where customers receive duplicate order confirmation emails for the same order.

Use the menu on the left to navigate to a specific patch page.
