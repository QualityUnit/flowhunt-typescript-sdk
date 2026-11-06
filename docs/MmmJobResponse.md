# MmmJobResponse

Represent MmmJobResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**model_id** | **string** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**model_version_id** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**started_at** | **string** |  | [default to undefined]
**finished_at** | **string** |  | [default to undefined]
**error_code** | **string** |  | [default to undefined]
**error_message** | **string** |  | [default to undefined]
**progress** | [**MmmJobProgress**](MmmJobProgress.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MmmJobResponse } from 'flowhunt';

const instance: MmmJobResponse = {
    id,
    model_id,
    kind,
    status,
    model_version_id,
    created_at,
    started_at,
    finished_at,
    error_code,
    error_message,
    progress,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
