# DomainSemanticMapResponse

REST response containing the domain-wide 2D semantic map payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**Array&lt;DomainSemanticPoint&gt;**](DomainSemanticPoint.md) |  | [default to undefined]
**clusters** | [**Array&lt;SemanticCluster&gt;**](SemanticCluster.md) |  | [default to undefined]
**edges** | [**Array&lt;SemanticEdge&gt;**](SemanticEdge.md) |  | [default to undefined]
**domains** | [**Array&lt;SemanticDomainLegendEntry&gt;**](SemanticDomainLegendEntry.md) |  | [default to undefined]
**meta** | [**DomainSemanticMapMeta**](DomainSemanticMapMeta.md) |  | [default to undefined]
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | [default to undefined]
**last_generated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { DomainSemanticMapResponse } from 'flowhunt';

const instance: DomainSemanticMapResponse = {
    points,
    clusters,
    edges,
    domains,
    meta,
    status,
    last_generated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
