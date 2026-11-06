# AdsSemanticPoint

One plotted point on the ChatGPT Ads semantic map.  Every point carries the ids of the campaign and ad group it belongs to, because the map is projected **once for the whole ad account** and the three surfaces that show it (account dashboard, campaign detail, ad group) filter that one projection. A shared projection is what keeps a hint in the same place whichever surface you look at it from — reprojecting per scope would move it.  ``group`` is the colour key: a hint and the pages its ad group targets share one. Fan-out queries belong to no ad group and carry ``None``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**type** | [**AdsSemanticPointType**](AdsSemanticPointType.md) |  | [default to undefined]
**x** | **number** |  | [default to undefined]
**y** | **number** |  | [default to undefined]
**cluster** | **string** |  | [optional] [default to undefined]
**label** | **string** |  | [default to undefined]
**group** | **string** |  | [optional] [default to undefined]
**groupId** | **string** |  | [optional] [default to undefined]
**campaignId** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**element** | **string** |  | [optional] [default to undefined]
**promptId** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AdsSemanticPoint } from 'flowhunt';

const instance: AdsSemanticPoint = {
    id,
    type,
    x,
    y,
    cluster,
    label,
    group,
    groupId,
    campaignId,
    url,
    element,
    promptId,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
