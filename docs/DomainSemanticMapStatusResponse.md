# DomainSemanticMapStatusResponse

Domain map status plus whether any prompt is currently opted in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | [default to undefined]
**last_generated_at** | **string** |  | [optional] [default to undefined]
**n_points** | **number** |  | [optional] [default to 0]
**n_clusters** | **number** |  | [optional] [default to 0]
**n_skipped** | **number** |  | [optional] [default to 0]
**prompt_updated_at** | **string** |  | [optional] [default to undefined]
**has_enabled_prompts** | **boolean** |  | [default to undefined]

## Example

```typescript
import { DomainSemanticMapStatusResponse } from 'flowhunt';

const instance: DomainSemanticMapStatusResponse = {
    status,
    last_generated_at,
    n_points,
    n_clusters,
    n_skipped,
    prompt_updated_at,
    has_enabled_prompts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
