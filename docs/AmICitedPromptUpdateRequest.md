# AmICitedPromptUpdateRequest

Request body with the editable fields of an AmICited prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content** | **string** |  | [optional] [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to undefined]
**country** | **string** |  | [optional] [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptUpdateRequest } from 'flowhunt';

const instance: AmICitedPromptUpdateRequest = {
    content,
    tag_id,
    schedule,
    semantic_map_enabled,
    country,
    providers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
