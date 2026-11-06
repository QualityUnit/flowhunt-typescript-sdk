# AmICitedLlmsTxtRunResponse

A free llms.txt generation — the same shape while running and once done.  ``content`` is the file itself, already stripped of the markdown fence the flow wraps it in, so the client can copy or download it verbatim. ``activity`` is the agent\'s tool calls so far, filled only while running.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**target** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**activity** | [**Array&lt;LlmsTxtActivitySchema&gt;**](LlmsTxtActivitySchema.md) |  | [optional] [default to undefined]
**content** | **string** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedLlmsTxtRunResponse } from 'flowhunt';

const instance: AmICitedLlmsTxtRunResponse = {
    run_id,
    workspace_id,
    target,
    status,
    activity,
    content,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
