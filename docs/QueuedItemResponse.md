# QueuedItemResponse

One kind of message still waiting in a workspace\'s queue, grouped.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_type** | **string** |  | [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**count** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { QueuedItemResponse } from 'flowhunt';

const instance: QueuedItemResponse = {
    event_type,
    title,
    count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
