# AmICitedGA4SettingsUpdateRequest

Retention and attribution windows bounded by the warehouse maximum.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_days** | **number** | Days of GA4 event history to retain (1 through 396) | [default to undefined]
**attribution_lookback_days** | **number** | Days before conversion eligible for GA4 attribution | [default to undefined]
**conversion_count_tolerance** | **number** | Allowed conversion-count delta | [optional] [default to 0]
**revenue_tolerance_micros** | **number** | Allowed attributed-revenue delta in micros | [optional] [default to 1]
**ad_cost_tolerance_micros** | **number** | Allowed imported ad-cost delta in micros | [optional] [default to 1]
**direct_unattributed_share_move_threshold** | **number** | Share movement that requires review | [optional] [default to 0.15]

## Example

```typescript
import { AmICitedGA4SettingsUpdateRequest } from 'flowhunt';

const instance: AmICitedGA4SettingsUpdateRequest = {
    retention_days,
    attribution_lookback_days,
    conversion_count_tolerance,
    revenue_tolerance_micros,
    ad_cost_tolerance_micros,
    direct_unattributed_share_move_threshold,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
