# AmICitedEshopLtvByOrders

Customers grouped by how many orders they have placed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**orders** | **number** |  | [default to undefined]
**customers** | **number** |  | [default to undefined]
**ltv_micros** | **number** |  | [default to undefined]
**contribution_per_customer_micros** | **number** |  | [default to undefined]
**lifespan_days** | **number** |  | [default to undefined]
**is_capped** | **boolean** | True for the folded tail. A customer with forty orders and one with eleven are the same finding. | [default to undefined]

## Example

```typescript
import { AmICitedEshopLtvByOrders } from 'flowhunt';

const instance: AmICitedEshopLtvByOrders = {
    orders,
    customers,
    ltv_micros,
    contribution_per_customer_micros,
    lifespan_days,
    is_capped,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
