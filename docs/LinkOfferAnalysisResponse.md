# LinkOfferAnalysisResponse

The state of the offered page\'s ranking lookup and report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**source_metrics** | [**BacklinkSourceMetricsSummarySchema**](BacklinkSourceMetricsSummarySchema.md) |  | [optional] [default to undefined]
**source_metrics_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [default to undefined]
**insights_state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkOfferAnalysisResponse } from 'flowhunt';

const instance: LinkOfferAnalysisResponse = {
    source_url,
    source_metrics,
    source_metrics_state,
    insights_state,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
