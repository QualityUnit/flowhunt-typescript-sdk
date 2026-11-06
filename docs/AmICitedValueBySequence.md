# AmICitedValueBySequence

Average revenue and contribution at one position in the order history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_sequence** | **number** | 6 means the 6th order or later. | [default to undefined]
**order_count** | **number** |  | [default to undefined]
**average_revenue_micros** | **number** |  | [default to undefined]
**average_cm2_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedValueBySequence } from 'flowhunt';

const instance: AmICitedValueBySequence = {
    order_sequence,
    order_count,
    average_revenue_micros,
    average_cm2_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
