# AmICitedClarityOverviewResponse

Site behaviour, its trend, its channels and the AI assistants.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | [**ClarityCoverageResponse**](ClarityCoverageResponse.md) |  | [default to undefined]
**comparison_start_date** | **string** |  | [default to undefined]
**comparison_end_date** | **string** |  | [default to undefined]
**summary** | [**ClaritySummaryResponse**](ClaritySummaryResponse.md) |  | [default to undefined]
**previous** | [**ClaritySummaryResponse**](ClaritySummaryResponse.md) |  | [default to undefined]
**signals** | [**Array&lt;ClaritySignalResponse&gt;**](ClaritySignalResponse.md) |  | [default to undefined]
**trend** | [**Array&lt;ClarityTrendPointResponse&gt;**](ClarityTrendPointResponse.md) |  | [default to undefined]
**channels** | [**Array&lt;ClaritySegmentResponse&gt;**](ClaritySegmentResponse.md) |  | [default to undefined]
**devices** | [**Array&lt;ClaritySegmentResponse&gt;**](ClaritySegmentResponse.md) | Sessions, friction and scroll depth per device type | [default to undefined]
**ai_sources** | [**Array&lt;ClaritySegmentResponse&gt;**](ClaritySegmentResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedClarityOverviewResponse } from 'flowhunt';

const instance: AmICitedClarityOverviewResponse = {
    coverage,
    comparison_start_date,
    comparison_end_date,
    summary,
    previous,
    signals,
    trend,
    channels,
    devices,
    ai_sources,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
