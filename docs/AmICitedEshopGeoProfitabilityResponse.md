# AmICitedEshopGeoProfitabilityResponse

Market profitability for one domain and window, checked against the shop.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**Array&lt;AmICitedEshopGeoProfitLine&gt;**](AmICitedEshopGeoProfitLine.md) |  | [default to undefined]
**cities** | [**Array&lt;AmICitedEshopGeoProfitLine&gt;**](AmICitedEshopGeoProfitLine.md) |  | [default to undefined]
**assertions** | [**Array&lt;AmICitedEshopConsistencyCheck&gt;**](AmICitedEshopConsistencyCheck.md) | Whether the geo mart still agrees with the daily mart it rolls up. | [default to undefined]
**margin_alerts** | [**Array&lt;AmICitedEshopMarginAlert&gt;**](AmICitedEshopMarginAlert.md) | Sustained runs outside the prior smoothed margin corridor. | [default to undefined]
**smoothing_window_days** | **number** |  | [default to undefined]
**alert_run_days** | **number** |  | [default to undefined]
**margin_corridor_half_width** | **number** |  | [default to undefined]
**margin_alert_status** | **string** |  | [default to undefined]
**margin_alert_unavailable_reason** | **string** |  | [default to undefined]
**margin_observation_count** | **number** |  | [default to undefined]
**margin_is_estimate** | **boolean** | Whether margin and contribution rest on assumed costs: the shop has no cost inputs, or some revenue in the window has no product cost. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**min_orders_for_confidence** | **number** | Shown in the UI, so the guardrail is stated rather than implied. | [default to undefined]

## Example

```typescript
import { AmICitedEshopGeoProfitabilityResponse } from 'flowhunt';

const instance: AmICitedEshopGeoProfitabilityResponse = {
    countries,
    cities,
    assertions,
    margin_alerts,
    smoothing_window_days,
    alert_run_days,
    margin_corridor_half_width,
    margin_alert_status,
    margin_alert_unavailable_reason,
    margin_observation_count,
    margin_is_estimate,
    currency_code,
    min_orders_for_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
