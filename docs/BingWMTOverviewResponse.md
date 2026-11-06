# BingWMTOverviewResponse

Totals and daily series for current and comparison periods.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**BingWMTMetricsResponse**](BingWMTMetricsResponse.md) |  | [optional] [default to undefined]
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] [default to undefined]
**comparison** | [**BingWMTMetricsResponse**](BingWMTMetricsResponse.md) |  | [optional] [default to undefined]
**changes** | [**BingWMTMetricChangesResponse**](BingWMTMetricChangesResponse.md) |  | [optional] [default to undefined]
**timeseries** | [**Array&lt;BingWMTDailyMetricsResponse&gt;**](BingWMTDailyMetricsResponse.md) |  | [default to undefined]
**comparison_timeseries** | [**Array&lt;BingWMTDailyMetricsResponse&gt;**](BingWMTDailyMetricsResponse.md) |  | [default to undefined]

## Example

```typescript
import { BingWMTOverviewResponse } from 'flowhunt';

const instance: BingWMTOverviewResponse = {
    current,
    freshness,
    comparison,
    changes,
    timeseries,
    comparison_timeseries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
