# AmICitedPromptCreateRequest

Request body to create a single AmICited prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**content** | **string** | Prompt text | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to false]
**country** | **string** | ISO alpha-2 tracking country | [optional] [default to 'US']
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptCreateRequest } from 'flowhunt';

const instance: AmICitedPromptCreateRequest = {
    domain_id,
    content,
    tag_id,
    schedule,
    semantic_map_enabled,
    country,
    providers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
