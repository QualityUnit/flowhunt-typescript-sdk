# ScheduledPromptListResponse

All scheduled prompts for a domain and the workspace\'s active cap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;ScheduledPrompt&gt;**](ScheduledPrompt.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**active_limit** | **number** |  | [default to undefined]

## Example

```typescript
import { ScheduledPromptListResponse } from 'flowhunt';

const instance: ScheduledPromptListResponse = {
    items,
    total,
    active_limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
