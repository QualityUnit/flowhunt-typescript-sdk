# LinkTargetAnchorMixResponse

A priority page\'s anchor profile and the next anchor to ask for (#11253).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**live_links** | **number** |  | [default to undefined]
**counts** | **{ [key: string]: number; }** |  | [default to undefined]
**anchors** | [**Array&lt;AnchorUseSchema&gt;**](AnchorUseSchema.md) |  | [default to undefined]
**over_optimized** | **boolean** | More than 30% exact-match anchors on five or more live links | [default to undefined]
**recommended_type** | [**AnchorType**](AnchorType.md) |  | [optional] [default to undefined]
**recommended_text** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkTargetAnchorMixResponse } from 'flowhunt';

const instance: LinkTargetAnchorMixResponse = {
    target_id,
    url,
    live_links,
    counts,
    anchors,
    over_optimized,
    recommended_type,
    recommended_text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
