# FlowSessionEvaluateClientJsMetadata

Metadata for evaluate-client-js hook events.  The widget receives this metadata, runs the script in a sandboxed iframe, and posts the result back via ``POST /flows/sessions/{id}/resume-hook``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hook_id** | **string** | Hook ID for resuming the hook | [default to undefined]
**hook_name** | **string** | Internal pyworkflow hook name | [default to undefined]
**script** | **string** | JS expression to evaluate in the visitor\&#39;s browser | [default to undefined]
**timeout_ms** | **number** | Maximum time the widget should wait before returning a timeout error | [optional] [default to 5000]
**request_id** | **string** | Correlates the request with the response posted back from the widget | [default to undefined]

## Example

```typescript
import { FlowSessionEvaluateClientJsMetadata } from 'flowhunt';

const instance: FlowSessionEvaluateClientJsMetadata = {
    hook_id,
    hook_name,
    script,
    timeout_ms,
    request_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
