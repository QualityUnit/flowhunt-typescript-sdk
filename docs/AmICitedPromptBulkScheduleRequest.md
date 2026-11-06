# AmICitedPromptBulkScheduleRequest

Request body to set the scan schedule on multiple AmICited prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**prompt_ids** | **Array&lt;string&gt;** | Prompt IDs to reschedule | [default to undefined]
**schedule** | [**AmICitedPromptSchedule**](AmICitedPromptSchedule.md) | Scan cadence to apply to every prompt | [default to undefined]
**semantic_map_enabled** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkScheduleRequest } from 'flowhunt';

const instance: AmICitedPromptBulkScheduleRequest = {
    domain_id,
    prompt_ids,
    schedule,
    semantic_map_enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
