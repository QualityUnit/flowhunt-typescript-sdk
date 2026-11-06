# AmICitedEshopRefillBucket

A fixed entry-order value band and the refill quality it produced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | **string** |  | [default to undefined]
**floor_micros** | **number** |  | [default to undefined]
**ceiling_micros** | **number** |  | [default to undefined]
**cohort_size** | **number** |  | [default to undefined]
**refill_by_window** | [**{ [key: string]: AmICitedEshopRefillWindow; }**](AmICitedEshopRefillWindow.md) |  | [default to undefined]
**second_order_value_micros** | **number** |  | [default to undefined]
**contribution_per_entry_customer_micros** | **number** |  | [default to undefined]
**has_enough_data** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopRefillBucket } from 'flowhunt';

const instance: AmICitedEshopRefillBucket = {
    bucket,
    floor_micros,
    ceiling_micros,
    cohort_size,
    refill_by_window,
    second_order_value_micros,
    contribution_per_entry_customer_micros,
    has_enough_data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
