# CompareUrlResponse

Full \"Compare any URL\" report payload (Deliverable B).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_url** | **string** |  | [default to undefined]
**ok** | **boolean** |  | [default to undefined]
**cited_ready** | **boolean** |  | [optional] [default to true]
**n_elements** | **number** |  | [default to undefined]
**distance_to_citation** | [**DistanceToCitationSchema**](DistanceToCitationSchema.md) |  | [optional] [default to undefined]
**nearest_rival** | [**NearestRivalSchema**](NearestRivalSchema.md) |  | [optional] [default to undefined]
**coverage** | [**Array&lt;CompareCoverageRowSchema&gt;**](CompareCoverageRowSchema.md) |  | [optional] [default to undefined]
**page_fit** | [**PageFitSchema**](PageFitSchema.md) |  | [optional] [default to undefined]
**missing_angles** | [**Array&lt;MissingAngleSchema&gt;**](MissingAngleSchema.md) |  | [optional] [default to undefined]
**winning_passage** | [**WinningPassageSchema**](WinningPassageSchema.md) |  | [optional] [default to undefined]
**citation_readiness** | **number** |  | [default to undefined]

## Example

```typescript
import { CompareUrlResponse } from 'flowhunt';

const instance: CompareUrlResponse = {
    target_url,
    ok,
    cited_ready,
    n_elements,
    distance_to_citation,
    nearest_rival,
    coverage,
    page_fit,
    missing_angles,
    winning_passage,
    citation_readiness,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
