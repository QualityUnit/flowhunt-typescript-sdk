# MmmModelVersionResponse

Represent MmmModelVersionResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**model_id** | **string** |  | [default to undefined]
**version** | **number** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**dataset_fingerprint** | **string** |  | [default to undefined]
**trained_at** | **string** |  | [default to undefined]
**result** | [**MmmModelResult**](MmmModelResult.md) |  | [default to undefined]
**diagnostics** | [**MmmDiagnostics**](MmmDiagnostics.md) |  | [default to undefined]
**comparable_to_previous** | **boolean** |  | [default to undefined]
**comparability_notes** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { MmmModelVersionResponse } from 'flowhunt';

const instance: MmmModelVersionResponse = {
    id,
    model_id,
    version,
    status,
    dataset_fingerprint,
    trained_at,
    result,
    diagnostics,
    comparable_to_previous,
    comparability_notes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
