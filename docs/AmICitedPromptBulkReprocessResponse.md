# AmICitedPromptBulkReprocessResponse

Acknowledges an on-demand reprocess request for many prompts.  ``queued`` counts the prompts a full reprocess was actually enqueued for; ``skipped`` counts the requested prompts left untouched because a run was already in flight (or the id does not exist under this workspace + domain).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**queued** | **number** |  | [default to undefined]
**skipped** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkReprocessResponse } from 'flowhunt';

const instance: AmICitedPromptBulkReprocessResponse = {
    queued,
    skipped,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
