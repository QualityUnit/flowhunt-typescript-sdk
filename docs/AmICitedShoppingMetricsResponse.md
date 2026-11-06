# AmICitedShoppingMetricsResponse

The Shopping report for one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**totals** | [**AmICitedShoppingTotals**](AmICitedShoppingTotals.md) |  | [default to undefined]
**previous** | [**AmICitedShoppingTotals**](AmICitedShoppingTotals.md) |  | [default to undefined]
**per_day** | [**Array&lt;AmICitedShoppingDay&gt;**](AmICitedShoppingDay.md) |  | [default to undefined]
**products** | [**Array&lt;AmICitedShoppingProduct&gt;**](AmICitedShoppingProduct.md) |  | [default to undefined]
**sellers** | [**Array&lt;AmICitedShoppingSeller&gt;**](AmICitedShoppingSeller.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedShoppingMetricsResponse } from 'flowhunt';

const instance: AmICitedShoppingMetricsResponse = {
    workspace_id,
    domain_id,
    range,
    totals,
    previous,
    per_day,
    products,
    sellers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
