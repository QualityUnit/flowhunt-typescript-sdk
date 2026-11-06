# GSCOverviewResponse

Totals and daily series for current and optional comparison periods.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**GSCMetricsResponse**](GSCMetricsResponse.md) |  | [optional] [default to undefined]
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] [default to undefined]
**comparison** | [**GSCMetricsResponse**](GSCMetricsResponse.md) |  | [optional] [default to undefined]
**changes** | [**GSCMetricChangesResponse**](GSCMetricChangesResponse.md) |  | [optional] [default to undefined]
**timeseries** | [**Array&lt;GSCDailyMetricsResponse&gt;**](GSCDailyMetricsResponse.md) |  | [default to undefined]
**comparison_timeseries** | [**Array&lt;GSCDailyMetricsResponse&gt;**](GSCDailyMetricsResponse.md) |  | [default to undefined]

## Example

```typescript
import { GSCOverviewResponse } from 'flowhunt';

const instance: GSCOverviewResponse = {
    current,
    freshness,
    comparison,
    changes,
    timeseries,
    comparison_timeseries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
