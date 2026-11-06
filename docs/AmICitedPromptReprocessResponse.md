# AmICitedPromptReprocessResponse

Acknowledges an on-demand prompt reprocess request.  ``status`` is ``\"queued\"`` when a full reprocess was enqueued, or ``\"already_processing\"`` when a run was already in flight (a no-op).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**prompt_id** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptReprocessResponse } from 'flowhunt';

const instance: AmICitedPromptReprocessResponse = {
    status,
    prompt_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
