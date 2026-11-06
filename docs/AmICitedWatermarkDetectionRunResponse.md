# AmICitedWatermarkDetectionRunResponse

Detector-scoped result; it is not an AI-authorship judgment.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**detection_status** | **string** |  | [optional] [default to undefined]
**detected** | **boolean** |  | [optional] [default to undefined]
**findings** | [**Array&lt;WatermarkFindingSchema&gt;**](WatermarkFindingSchema.md) |  | [optional] [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**errors** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedWatermarkDetectionRunResponse } from 'flowhunt';

const instance: AmICitedWatermarkDetectionRunResponse = {
    run_id,
    workspace_id,
    status,
    detection_status,
    detected,
    findings,
    warnings,
    errors,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
