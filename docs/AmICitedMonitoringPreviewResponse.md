# AmICitedMonitoringPreviewResponse

Forecast before and after a proposed monitoring change, without applying it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**before** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | [default to undefined]
**after** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | [default to undefined]
**owner_before** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | [default to undefined]
**owner_after** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | [default to undefined]
**delta** | [**AmICitedMonitoringDeltaResponse**](AmICitedMonitoringDeltaResponse.md) |  | [default to undefined]
**allowance_after** | [**AmICitedMonitoringProjectedAllowanceResponse**](AmICitedMonitoringProjectedAllowanceResponse.md) |  | [default to undefined]
**deduplicated_count** | **number** |  | [default to undefined]
**period_end** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedMonitoringPreviewResponse } from 'flowhunt';

const instance: AmICitedMonitoringPreviewResponse = {
    before,
    after,
    owner_before,
    owner_after,
    delta,
    allowance_after,
    deduplicated_count,
    period_end,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
