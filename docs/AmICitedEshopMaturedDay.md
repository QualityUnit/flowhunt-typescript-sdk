# AmICitedEshopMaturedDay

One day, as the ledger booked it and as its cohort has matured it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**booked_profit_micros** | **number** | The ledger\&#39;s own Profit column for this day, unchanged. | [default to undefined]
**matured_profit_micros** | **number** | The same day plus the contribution of later orders by the customers it acquired. | [default to undefined]
**recurring_uplift_micros** | **number** |  | [default to undefined]
**days_to_green** | **number** |  | [default to undefined]
**observed_days** | **number** | How long this day has been watched, which bounds how far it could have matured. | [default to undefined]
**repeat_orders** | **number** |  | [default to undefined]
**repeat_customers** | **number** |  | [default to undefined]
**acquired_customers** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopMaturedDay } from 'flowhunt';

const instance: AmICitedEshopMaturedDay = {
    date,
    booked_profit_micros,
    matured_profit_micros,
    recurring_uplift_micros,
    days_to_green,
    observed_days,
    repeat_orders,
    repeat_customers,
    acquired_customers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
