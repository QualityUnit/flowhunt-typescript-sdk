# AmICitedEshopTradingDaySlot

One week-of-month or payday bucket, with the trading-day count its average was formed over.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slot** | **number** |  | [default to undefined]
**trading_days** | **number** | How many trading days fell in this bucket — the divisor, shown. | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**revenue_per_trading_day_micros** | **number** |  | [default to undefined]
**is_representative** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopTradingDaySlot } from 'flowhunt';

const instance: AmICitedEshopTradingDaySlot = {
    slot,
    trading_days,
    orders,
    revenue_net_micros,
    cm2_micros,
    revenue_per_trading_day_micros,
    is_representative,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
