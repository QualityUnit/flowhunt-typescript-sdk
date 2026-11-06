# SemanticMapResponse

REST response containing a prompt\'s semantic scatter-map payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**Array&lt;SemanticPoint&gt;**](SemanticPoint.md) |  | [default to undefined]
**clusters** | [**Array&lt;SemanticCluster&gt;**](SemanticCluster.md) |  | [default to undefined]
**edges** | [**Array&lt;SemanticEdge&gt;**](SemanticEdge.md) |  | [default to undefined]
**domains** | [**Array&lt;SemanticScatterDomainScore&gt;**](SemanticScatterDomainScore.md) |  | [optional] [default to undefined]
**meta** | [**SemanticMapMeta**](SemanticMapMeta.md) |  | [default to undefined]
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | [default to undefined]
**last_generated_at** | **string** |  | [optional] [default to undefined]
**prompt_updated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SemanticMapResponse } from 'flowhunt';

const instance: SemanticMapResponse = {
    points,
    clusters,
    edges,
    domains,
    meta,
    status,
    last_generated_at,
    prompt_updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
