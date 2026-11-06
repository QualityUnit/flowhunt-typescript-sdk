# AmICitedEshopProductCostUpsertRequest

One product\'s purchase cost over one period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  | [default to undefined]
**effective_from** | **string** |  | [default to undefined]
**effective_to** | **string** |  | [optional] [default to undefined]
**unit_cost_micros** | **number** |  | [default to undefined]
**cost_source** | [**CostSource**](CostSource.md) | How the operator supplied this figure. | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopProductCostUpsertRequest } from 'flowhunt';

const instance: AmICitedEshopProductCostUpsertRequest = {
    product_key,
    effective_from,
    effective_to,
    unit_cost_micros,
    cost_source,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
