# LinkDemandEvidence

Explain why a snapshot candidate ranked and where it points.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | **string** |  | [default to undefined]
**keyword** | **string** |  | [default to undefined]
**since** | **string** |  | [optional] [default to undefined]
**until** | **string** |  | [optional] [default to undefined]
**clicks** | **number** |  | [optional] [default to undefined]
**impressions** | **number** |  | [optional] [default to undefined]
**conversions** | **number** |  | [optional] [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**planner** | [**LinkDemandPlannerProvenance**](LinkDemandPlannerProvenance.md) |  | [optional] [default to undefined]
**incoming_links** | **number** |  | [optional] [default to undefined]
**match_type** | **string** |  | [default to undefined]
**destination_confidence** | **string** |  | [default to undefined]
**stale_metrics** | **boolean** |  | [optional] [default to false]
**explanation** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkDemandEvidence } from 'flowhunt';

const instance: LinkDemandEvidence = {
    source,
    keyword,
    since,
    until,
    clicks,
    impressions,
    conversions,
    search_volume,
    planner,
    incoming_links,
    match_type,
    destination_confidence,
    stale_metrics,
    explanation,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
