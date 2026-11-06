# AmICitedEshopPreviewsResponse

Every thumbnail the report directory draws.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**Array&lt;AmICitedEshopMarketPreview&gt;**](AmICitedEshopMarketPreview.md) |  | [default to undefined]
**hours** | [**Array&lt;AmICitedEshopHourPreview&gt;**](AmICitedEshopHourPreview.md) |  | [default to undefined]
**products** | [**Array&lt;AmICitedEshopNamedCount&gt;**](AmICitedEshopNamedCount.md) |  | [default to undefined]
**segments** | [**Array&lt;AmICitedEshopNamedCount&gt;**](AmICitedEshopNamedCount.md) |  | [default to undefined]
**entry_products** | [**Array&lt;AmICitedEshopEntryProductPreview&gt;**](AmICitedEshopEntryProductPreview.md) |  | [default to undefined]
**customers** | [**AmICitedEshopCustomerPreview**](AmICitedEshopCustomerPreview.md) |  | [default to undefined]
**cross_source** | [**Array&lt;AmICitedEshopPaidOrganicPreview&gt;**](AmICitedEshopPaidOrganicPreview.md) |  | [default to undefined]
**replenishment_gaps** | [**Array&lt;AmICitedEshopReplenishmentGapPreview&gt;**](AmICitedEshopReplenishmentGapPreview.md) |  | [default to undefined]
**cost_coverage** | [**AmICitedEshopCostCoveragePreview**](AmICitedEshopCostCoveragePreview.md) |  | [default to undefined]
**top_bundle** | [**AmICitedEshopBundlePreview**](AmICitedEshopBundlePreview.md) |  | [optional] [default to undefined]
**preview_rows** | **number** | How many rows each ranked preview carries, stated so a truncated thumbnail is visible as one. | [default to undefined]

## Example

```typescript
import { AmICitedEshopPreviewsResponse } from 'flowhunt';

const instance: AmICitedEshopPreviewsResponse = {
    countries,
    hours,
    products,
    segments,
    entry_products,
    customers,
    cross_source,
    replenishment_gaps,
    cost_coverage,
    top_bundle,
    preview_rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
