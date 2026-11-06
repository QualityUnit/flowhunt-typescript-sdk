# AmICitedEshopProductBuyerLifetime

What this product\'s buyers are worth, and how long they stay.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**buyers** | **number** | Buyers the segment mart knows. A customer imported since its last whole-table refresh has orders but no standing yet, so this can sit below the repeat block\&#39;s count. | [default to undefined]
**ltv_micros** | **number** |  | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]
**lifespan_days** | **number** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**churned** | **number** |  | [default to undefined]
**churn_rate** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductBuyerLifetime } from 'flowhunt';

const instance: AmICitedEshopProductBuyerLifetime = {
    buyers,
    ltv_micros,
    contribution_micros,
    lifespan_days,
    orders,
    churned,
    churn_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
