# SemanticMapStatusResponse

Lightweight generation status, without the points payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | [default to undefined]
**last_generated_at** | **string** |  | [optional] [default to undefined]
**n_points** | **number** |  | [optional] [default to 0]
**n_clusters** | **number** |  | [optional] [default to 0]
**n_skipped** | **number** |  | [optional] [default to 0]
**prompt_updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SemanticMapStatusResponse } from 'flowhunt';

const instance: SemanticMapStatusResponse = {
    status,
    last_generated_at,
    n_points,
    n_clusters,
    n_skipped,
    prompt_updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
