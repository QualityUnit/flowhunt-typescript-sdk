# AmICitedPaidGapsResponse

One page of paid-proven gaps, ordered by cumulative historic spend.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedPaidGapDateRangeResponse**](AmICitedPaidGapDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedPaidGapDateRangeResponse**](AmICitedPaidGapDateRangeResponse.md) |  | [optional] [default to undefined]
**thresholds** | [**AmICitedPaidGapThresholdsResponse**](AmICitedPaidGapThresholdsResponse.md) |  | [default to undefined]
**coverage** | [**AmICitedPaidGapCoverageResponse**](AmICitedPaidGapCoverageResponse.md) |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedPaidGapRowResponse&gt;**](AmICitedPaidGapRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**credits_charged** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AmICitedPaidGapsResponse } from 'flowhunt';

const instance: AmICitedPaidGapsResponse = {
    date_range,
    comparison_date_range,
    thresholds,
    coverage,
    platforms,
    items,
    total,
    credits_charged,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
