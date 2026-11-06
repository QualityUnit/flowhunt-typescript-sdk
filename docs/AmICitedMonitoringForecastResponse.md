# AmICitedMonitoringForecastResponse

Paginated monitoring forecast with allowance and owner-wide aggregate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **string** |  | [default to undefined]
**period_start** | **string** |  | [default to undefined]
**period_end** | **string** |  | [default to undefined]
**billing_mode** | **string** |  | [default to undefined]
**allowance** | [**AmICitedMonitoringAllowanceResponse**](AmICitedMonitoringAllowanceResponse.md) |  | [default to undefined]
**summary** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | [default to undefined]
**owner_aggregate** | [**AmICitedMonitoringSummaryResponse**](AmICitedMonitoringSummaryResponse.md) |  | [default to undefined]
**items** | [**Array&lt;AmICitedMonitoringItemResponse&gt;**](AmICitedMonitoringItemResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedMonitoringForecastResponse } from 'flowhunt';

const instance: AmICitedMonitoringForecastResponse = {
    scope,
    period_start,
    period_end,
    billing_mode,
    allowance,
    summary,
    owner_aggregate,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
