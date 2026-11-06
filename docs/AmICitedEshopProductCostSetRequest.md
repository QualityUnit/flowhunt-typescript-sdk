# AmICitedEshopProductCostSetRequest

What one product costs from today onward.  No dates: this is the products table\'s one-field edit, and the date is always today. A period the operator dates themselves goes through the upsert request above, which carries both ends.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_key** | **string** |  | [default to undefined]
**unit_cost_micros** | **number** | Integer micros, so a cent survives the round trip | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductCostSetRequest } from 'flowhunt';

const instance: AmICitedEshopProductCostSetRequest = {
    product_key,
    unit_cost_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
