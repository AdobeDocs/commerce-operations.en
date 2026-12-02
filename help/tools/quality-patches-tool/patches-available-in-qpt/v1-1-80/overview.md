---
title: 'Overview: [!DNL Quality Patches Tool] (QPT) v1.1.80'
description: This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.80.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-06-11T01:10:37.916Z'
TQID: 'https://experienceleague.adobe.com/q2sNWUJQCm4eRUP8RusytBAqQoscU4F9qDtDIeNmm6E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
# Overview: [!DNL Quality Patches Tool] (QPT) v1.1.80

This sub-section provides a detailed description of the issues fixed by the patches available in [!DNL Quality Patches Tool] (QPT) v1.1.80.

QPT v1.1.80 includes the following patches:

1. **[ACP2E-4493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4493.md)**: Fixes the issue where the Sales Order Archive grid displays an incorrect order status when asynchronous indexing is enabled.
1. **[ACP2E-4239](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4239.md)**: Fixes the issue where admin grid filters using date attributes return no results due to timezone mismatch between the selected date, stored [!DNL UTC] values, and the configured store timezone.
1. **[ACP2E-4481](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4481.md)**: Fixes the issue where bundle product saleability is recalculated incorrectly after order cancellation.
1. **[ACP2E-4472](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4472.md)**: Fixes the issue where a null quote record is created in the `quote` database table during the **[!UICONTROL Login as Customer]** flow.
1. **[ACP2E-4488](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4488.md)**: Fixes the issue where saving or editing products in Admin is slow for products with large attribute sets.
1. **[ACP2E-4610](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4610.md)**: Fixes the issue where the `sales_clean_quotes` cron job has performance issues.
1. **[ACP2E-4552](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4552.md)**: Fixes the issue where the company status isn't returned in the GraphQL response.
1. **[ACP2E-4496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4496.md)**: Fixes the issue where the analytics cron job causes performance degradation during execution, resulting in improved overall system performance.
1. **[ACP2E-4533](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4533.md)**: Fixes the issue where placeholder images don't load on the storefront when a store code is included in the URL.
1. **[ACP2E-4615](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4615.md)**: Fixes the issue where online order refunds fail with a PayPal error stating *PayPal gateway rejects the request. Internal Error.*.
1. **[ACP2E-4626](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4626.md)**: Fixes the issue where some Storefront JavaScript files were requested and executed twice, causing intermittent duplicate loads and unstable behavior.
1. **[ACP2E-4813](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4813.md)**: Fixes the issue where USPS shipping methods are unavailable at checkout and shipping estimates are incorrect for certain products, including orders that split into multiple packages.
1. **[ACP2E-4653](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4653.md)**: Fixes the issue where the cart price rule condition attribute scope for **[!UICONTROL Category (Parent Only)]** and **[!UICONTROL Category (Children Only)]** isn't exposed when retrieving or updating rules through the [!DNL REST] API.
1. **[ACP2E-4808](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4808.md)**: Fixes the issue where the Weight attribute on the storefront product page displays only a raw numeric value in the **[!UICONTROL Additional Information]** or **[!UICONTROL More Information]** section without the configured unit of measurement (lbs or kgs).
1. **[ACP2E-4156](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4156.md)**: Fixes the issue where shipping address validation in the [!DNL REST] API doesn't adhere to the attribute configuration defined in Admin.
1. **[ACSD-53502](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acsd-53502.md)**: Fixes the issue where **[!UICONTROL Add to Cart]** intermittently fails on the storefront in iOS [!DNL Safari] due to recursive calls to the New Relic monitoring script, causing page reloads.

Use the menu on the left to navigate to a specific patch page.
