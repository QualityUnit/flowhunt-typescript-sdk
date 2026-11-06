# AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries

What one source reported, day by day, under the platform\'s own name.  One series per figure, because the report directory draws a card per report a source serves: six cards showing that source\'s keyword count would say nothing about which of them answers which question.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**keywords** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**clicks** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**impressions** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**campaigns** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Empty for an organic source, which has no campaigns — a different statement from having none running. | [default to undefined]
**pages** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**directories** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Empty for a paid source: a directory is derived on the organic write path and no paid row carries one. | [default to undefined]

## Example

```typescript
import { AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries } from 'flowhunt';

const instance: AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries = {
    platform,
    keywords,
    clicks,
    impressions,
    campaigns,
    pages,
    directories,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
