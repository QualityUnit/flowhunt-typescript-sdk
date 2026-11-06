# AmICitedEshopCurrency

One currency the shop was paid in, on both sides of the conversion.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** | In the domain\&#39;s reporting currency, so rows are comparable to each other. | [default to undefined]
**original_total_micros** | **number** | In this row\&#39;s own currency, so it reconciles against the shop\&#39;s books and is NOT comparable across rows. | [default to undefined]

## Example

```typescript
import { AmICitedEshopCurrency } from 'flowhunt';

const instance: AmICitedEshopCurrency = {
    currency_code,
    orders,
    revenue_net_micros,
    original_total_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
