# AmICitedPeriodAlignment

One calendar bucket\'s spend and demand shares with nullable ad observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**period** | **string** | Day of month 1-31, or a YYYY-MM month. | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_micros** | **number** |  | [default to undefined]
**spend_share** | **number** |  | [default to undefined]
**order_share** | **number** |  | [default to undefined]
**share_gap** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedPeriodAlignment } from 'flowhunt';

const instance: AmICitedPeriodAlignment = {
    period,
    spend_micros,
    orders,
    revenue_micros,
    spend_share,
    order_share,
    share_gap,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
