# AmICitedEshopStatusMapEntry

What one of a shop\'s own order status names means.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_status_raw** | **string** |  | [default to undefined]
**order_state** | [**OrderState**](OrderState.md) |  | [default to undefined]
**is_cancelled** | **boolean** |  | [optional] [default to false]
**counts_as_realized_revenue** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopStatusMapEntry } from 'flowhunt';

const instance: AmICitedEshopStatusMapEntry = {
    order_status_raw,
    order_state,
    is_cancelled,
    counts_as_realized_revenue,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
