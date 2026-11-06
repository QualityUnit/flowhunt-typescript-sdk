# AgentGridUpdateRequest

Schema for editing an existing Flow Table\'s name / description.  Both fields are optional — only those present in the body are applied. The schema itself is immutable after creation: rows can be inserted, edited, and deleted, but columns cannot be added or removed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AgentGridUpdateRequest } from 'flowhunt';

const instance: AgentGridUpdateRequest = {
    name,
    description,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
