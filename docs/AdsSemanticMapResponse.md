# AdsSemanticMapResponse

REST response carrying the ChatGPT Ads 2D semantic map.  One document for the whole ad account; each point names the campaign and ad group it belongs to so the dashboard, a campaign and an ad group can each show the part that concerns them without reprojecting.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**Array&lt;AdsSemanticPoint&gt;**](AdsSemanticPoint.md) |  | [default to undefined]
**clusters** | [**Array&lt;SemanticCluster&gt;**](SemanticCluster.md) |  | [default to undefined]
**groups** | [**Array&lt;AdsSemanticGroupEntry&gt;**](AdsSemanticGroupEntry.md) |  | [default to undefined]
**meta** | [**DomainSemanticMapMeta**](DomainSemanticMapMeta.md) |  | [default to undefined]
**status** | [**SemanticMapStatus**](SemanticMapStatus.md) |  | [default to undefined]
**last_generated_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AdsSemanticMapResponse } from 'flowhunt';

const instance: AdsSemanticMapResponse = {
    points,
    clusters,
    groups,
    meta,
    status,
    last_generated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
