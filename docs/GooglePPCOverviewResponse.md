# GooglePPCOverviewResponse

Current/comparison totals and daily series.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current** | [**Array&lt;GooglePPCMetricsResponse&gt;**](GooglePPCMetricsResponse.md) |  | [default to undefined]
**comparison** | [**Array&lt;GooglePPCMetricsResponse&gt;**](GooglePPCMetricsResponse.md) |  | [default to undefined]
**timeseries** | [**Array&lt;GooglePPCDailyMetricsResponse&gt;**](GooglePPCDailyMetricsResponse.md) |  | [default to undefined]
**comparison_timeseries** | [**Array&lt;GooglePPCDailyMetricsResponse&gt;**](GooglePPCDailyMetricsResponse.md) |  | [default to undefined]

## Example

```typescript
import { GooglePPCOverviewResponse } from 'flowhunt';

const instance: GooglePPCOverviewResponse = {
    current,
    comparison,
    timeseries,
    comparison_timeseries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
