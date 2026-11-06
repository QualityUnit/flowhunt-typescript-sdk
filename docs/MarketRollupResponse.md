# MarketRollupResponse

Traffic by hreflang language across the workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | [**Array&lt;MarketRollupRowSchema&gt;**](MarketRollupRowSchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [default to undefined]
**comparison_date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [optional] [default to undefined]
**comparison_rows** | [**Array&lt;MarketRollupRowSchema&gt;**](MarketRollupRowSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MarketRollupResponse } from 'flowhunt';

const instance: MarketRollupResponse = {
    rows,
    total,
    date_range,
    comparison_date_range,
    comparison_rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
