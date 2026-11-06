# BatchImpactItemSchema

One event\'s before/after association, for the list and calendar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_key** | **string** |  | [default to undefined]
**lead_up** | [**BatchWindowResultSchema**](BatchWindowResultSchema.md) |  | [default to undefined]
**after** | [**BatchWindowResultSchema**](BatchWindowResultSchema.md) |  | [default to undefined]

## Example

```typescript
import { BatchImpactItemSchema } from 'flowhunt';

const instance: BatchImpactItemSchema = {
    event_key,
    lead_up,
    after,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
