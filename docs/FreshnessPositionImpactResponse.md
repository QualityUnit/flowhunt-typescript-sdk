# FreshnessPositionImpactResponse

Freshness against citation rank across every cited URL of a domain.  ``hosts`` is every host present in ``points``, so the chart can offer a side filter without deriving it and disagreeing on ordering.  ``analyzed_urls`` / ``total_urls`` say how much of the cited set the dots represent: nine dots mean something different out of ten cited pages than out of four hundred.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analyzed_urls** | **number** |  | [optional] [default to 0]
**total_urls** | **number** |  | [optional] [default to 0]
**coverage** | **number** |  | [optional] [default to 0.0]
**coverage_reasons** | [**FreshnessCoverageReasonsSchema**](FreshnessCoverageReasonsSchema.md) |  | [optional] [default to undefined]
**own_host** | **string** |  | [default to undefined]
**hosts** | **Array&lt;string&gt;** |  | [default to undefined]
**points** | [**Array&lt;FreshnessPositionPointSchema&gt;**](FreshnessPositionPointSchema.md) |  | [default to undefined]

## Example

```typescript
import { FreshnessPositionImpactResponse } from 'flowhunt';

const instance: FreshnessPositionImpactResponse = {
    analyzed_urls,
    total_urls,
    coverage,
    coverage_reasons,
    own_host,
    hosts,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
