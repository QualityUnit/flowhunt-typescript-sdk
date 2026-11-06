# AmICitedEshopMaturationSummary

The headline figures over every day in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**median_days_to_green** | **number** |  | [default to undefined]
**fastest_days_to_green** | **number** |  | [default to undefined]
**slowest_days_to_green** | **number** |  | [default to undefined]
**loss_days** | **number** |  | [default to undefined]
**loss_days_turned_green** | **number** |  | [default to undefined]
**still_red** | **number** |  | [default to undefined]
**still_red_without_acquisition** | **number** | Still red and with nobody acquired, so no repeat custom can ever rescue them. | [default to undefined]
**booked_total_micros** | **number** |  | [default to undefined]
**matured_total_micros** | **number** |  | [default to undefined]
**recurring_uplift_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopMaturationSummary } from 'flowhunt';

const instance: AmICitedEshopMaturationSummary = {
    median_days_to_green,
    fastest_days_to_green,
    slowest_days_to_green,
    loss_days,
    loss_days_turned_green,
    still_red,
    still_red_without_acquisition,
    booked_total_micros,
    matured_total_micros,
    recurring_uplift_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
