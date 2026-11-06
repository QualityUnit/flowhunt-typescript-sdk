# AmICitedAdPeriodPerformance

Daily or weekly CPO and ROAS, overall or for one platform.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period_start** | **string** |  | [default to undefined]
**period_end** | **string** |  | [default to undefined]
**ad_platform** | **string** |  | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**orders** | **number** | All shop orders on the row with no platform; on a platform row, the orders last-click attributed to that platform, an estimate. | [default to undefined]
**revenue_micros** | **number** | All shop revenue on the row with no platform; on a platform row, the revenue last-click attributed to that platform, an estimate. | [default to undefined]
**cpo_micros** | **number** |  | [default to undefined]
**roas** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedAdPeriodPerformance } from 'flowhunt';

const instance: AmICitedAdPeriodPerformance = {
    period_start,
    period_end,
    ad_platform,
    spend_micros,
    orders,
    revenue_micros,
    cpo_micros,
    roas,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
