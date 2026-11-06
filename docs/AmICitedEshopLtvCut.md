# AmICitedEshopLtvCut

One value of one attribute, and what those customers are worth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dimension** | **string** | country, channel, acquisition_source, buyer_type, first_order_size, first_product, first_category or first_brand — how the customer arrived, never how they were valued. acquisition_source is the first order\&#39;s campaign source (UTM); not_recorded when the order carries none. | [default to undefined]
**value** | **string** |  | [default to undefined]
**customers** | **number** |  | [default to undefined]
**ltv_micros** | **number** |  | [default to undefined]
**contribution_per_customer_micros** | **number** |  | [default to undefined]
**orders_per_customer** | **number** |  | [default to undefined]
**has_enough_data** | **boolean** | False below the shared observation floor: a figure behind a handful of customers is an anecdote. | [default to undefined]

## Example

```typescript
import { AmICitedEshopLtvCut } from 'flowhunt';

const instance: AmICitedEshopLtvCut = {
    dimension,
    value,
    customers,
    ltv_micros,
    contribution_per_customer_micros,
    orders_per_customer,
    has_enough_data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
