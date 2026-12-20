# AmICitedPromptBulkCreateRequest

Request body to create multiple AmICited prompts at once.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**contents** | **Array&lt;string&gt;** | Prompt texts | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) |  | [optional] [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to false]
**priority** | **boolean** | Use DataForSEO\&#39;s high-priority queue (results in ~5 min instead of ~45, billed double per result page). Newly created prompts on active domains are dispatched immediately; omit this for the standard provider queue. | [optional] [default to false]
**country** | **string** | ISO alpha-2 tracking country | [optional] [default to 'US']
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**update_duplicates** | **boolean** | Also apply schedule, providers, tag and semantic map to prompts that already exist with the same text and country. | [optional] [default to false]

## Example

```typescript
import { AmICitedPromptBulkCreateRequest } from 'flowhunt';

const instance: AmICitedPromptBulkCreateRequest = {
    domain_id,
    contents,
    tag_id,
    schedule,
    semantic_map_enabled,
    priority,
    country,
    providers,
    update_duplicates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
