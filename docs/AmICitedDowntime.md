# AmICitedDowntime

Site downtime in the report window and the ad spend estimated during it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**windows** | [**Array&lt;AmICitedDowntimeWindow&gt;**](AmICitedDowntimeWindow.md) |  | [optional] [default to undefined]
**down_minutes** | **number** |  | [optional] [default to 0]
**days** | [**Array&lt;AmICitedDowntimeDay&gt;**](AmICitedDowntimeDay.md) |  | [optional] [default to undefined]
**estimated_spend** | [**Array&lt;AmICitedDowntimePlatformSpend&gt;**](AmICitedDowntimePlatformSpend.md) |  | [optional] [default to undefined]
**estimated_spend_total_micros** | **number** | Estimate of spend that ran while the site was down, in the report currency, summed over platforms. | [optional] [default to 0]
**timezone** | **string** | Shop timezone the days and hours are read in. | [optional] [default to 'UTC']

## Example

```typescript
import { AmICitedDowntime } from 'flowhunt';

const instance: AmICitedDowntime = {
    windows,
    down_minutes,
    days,
    estimated_spend,
    estimated_spend_total_micros,
    timezone,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
