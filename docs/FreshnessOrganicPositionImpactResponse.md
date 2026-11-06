# FreshnessOrganicPositionImpactResponse

Freshness against organic search rank across a domain\'s own pages.  ``analyzed_urls`` / ``total_urls`` are out of the top pages actually read (capped at the chart\'s page limit), not the domain\'s whole URL set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analyzed_urls** | **number** |  | [optional] [default to 0]
**total_urls** | **number** |  | [optional] [default to 0]
**coverage** | **number** |  | [optional] [default to 0.0]
**coverage_reasons** | [**FreshnessCoverageReasonsSchema**](FreshnessCoverageReasonsSchema.md) |  | [optional] [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [default to undefined]
**points** | [**Array&lt;FreshnessOrganicPositionPointSchema&gt;**](FreshnessOrganicPositionPointSchema.md) |  | [default to undefined]

## Example

```typescript
import { FreshnessOrganicPositionImpactResponse } from 'flowhunt';

const instance: FreshnessOrganicPositionImpactResponse = {
    analyzed_urls,
    total_urls,
    coverage,
    coverage_reasons,
    providers,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
