# AmICitedPromptExportResponse

Response payload for a prompt\'s provider-response export report.  ``markdown`` is the full self-contained report (metadata table, fan-out queries, provider summary, per-provider answers) rendered server-side by the prompt export service — the same document article generation consumes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**markdown** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptExportResponse } from 'flowhunt';

const instance: AmICitedPromptExportResponse = {
    prompt_id,
    workspace_id,
    domain_id,
    markdown,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
