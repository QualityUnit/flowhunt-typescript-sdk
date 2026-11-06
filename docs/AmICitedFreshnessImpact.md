# AmICitedFreshnessImpact

Cited-page freshness against citation position, with its coverage.  A *correlation*, not a causal claim: an actively maintained site plausibly produces both fresher pages and better citations. ``coverage`` says how much of the cited set has actually been analyzed, so a thin sample is visible.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bands** | [**Array&lt;AmICitedFreshnessBand&gt;**](AmICitedFreshnessBand.md) |  | [default to undefined]
**points** | [**Array&lt;AmICitedFreshnessPoint&gt;**](AmICitedFreshnessPoint.md) |  | [optional] [default to undefined]
**analyzed_urls** | **number** |  | [default to undefined]
**total_urls** | **number** |  | [default to undefined]
**coverage** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedFreshnessImpact } from 'flowhunt';

const instance: AmICitedFreshnessImpact = {
    bands,
    points,
    analyzed_urls,
    total_urls,
    coverage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
