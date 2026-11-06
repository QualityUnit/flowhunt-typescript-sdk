# AmICitedQueryFanOutRunResponse

A free Query Fan-Out — the same shape while running and once done.  There is no per-item progress to report (the work is a single flow call), so the client polls ``status`` alone and renders ``queries`` when it lands.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**query** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**queries** | [**Array&lt;FanOutQuerySchema&gt;**](FanOutQuerySchema.md) |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedQueryFanOutRunResponse } from 'flowhunt';

const instance: AmICitedQueryFanOutRunResponse = {
    run_id,
    workspace_id,
    query,
    status,
    queries,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
