# AmICitedEshopProfitWindow

Profit and margin over one cockpit window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**window_days** | **number** |  | [default to undefined]
**observed_days** | **number** |  | [default to undefined]
**company_profit_micros** | **number** |  | [default to undefined]
**revenue_micros** | **number** |  | [default to undefined]
**margin** | **number** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**margin_is_estimate** | **boolean** | Whether this window\&#39;s profit and margin rest on assumed costs: the shop has no cost inputs, or some revenue in it has no purchase cost. | [default to undefined]

## Example

```typescript
import { AmICitedEshopProfitWindow } from 'flowhunt';

const instance: AmICitedEshopProfitWindow = {
    window_days,
    observed_days,
    company_profit_micros,
    revenue_micros,
    margin,
    unavailable_reason,
    margin_is_estimate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
