# AmICitedPromptResponseHistoryResponse

Browsable per-provider history of scraped AI answers for one prompt.  Runs are ordered newest first; the frontend scrub picks a run and swaps its answer, cited sources and brand mentions into the response panel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**prompt_id** | **string** |  | [default to undefined]
**provider** | **string** |  | [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**runs** | [**Array&lt;AmICitedPromptResponseRun&gt;**](AmICitedPromptResponseRun.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptResponseHistoryResponse } from 'flowhunt';

const instance: AmICitedPromptResponseHistoryResponse = {
    workspace_id,
    domain_id,
    prompt_id,
    provider,
    range,
    runs,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
