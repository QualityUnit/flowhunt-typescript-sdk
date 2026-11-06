# AmICitedEshopEntryProductPreview

One first purchase, and how many of the customers it won came back.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_name** | **string** |  | [default to undefined]
**customers** | **number** | Customers acquired in the window whose first order carried this product. | [default to undefined]
**repeat_customers** | **number** | How many of them reached a second order. Stated beside the cohort, never as a share alone: one in one and three hundred in six hundred are the same number and not the same finding. | [default to undefined]

## Example

```typescript
import { AmICitedEshopEntryProductPreview } from 'flowhunt';

const instance: AmICitedEshopEntryProductPreview = {
    product_name,
    customers,
    repeat_customers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
