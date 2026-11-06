# AmICitedSourcesMetricsResponse

Response payload for the AmICited sources metrics view.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**stats** | [**AmICitedSourcesStats**](AmICitedSourcesStats.md) |  | [default to undefined]
**providers** | [**Array&lt;AmICitedSeriesMeta&gt;**](AmICitedSeriesMeta.md) |  | [default to undefined]
**dates** | **Array&lt;string&gt;** |  | [default to undefined]
**provider_series** | [**Array&lt;AmICitedSourceProviderSeries&gt;**](AmICitedSourceProviderSeries.md) |  | [default to undefined]
**domain_series** | [**Array&lt;AmICitedSourceDomainSeries&gt;**](AmICitedSourceDomainSeries.md) |  | [default to undefined]
**url_series** | [**Array&lt;AmICitedSourceUrlSeries&gt;**](AmICitedSourceUrlSeries.md) |  | [default to undefined]
**domains** | [**Array&lt;AmICitedSourceDomainRow&gt;**](AmICitedSourceDomainRow.md) |  | [default to undefined]
**urls** | [**Array&lt;AmICitedSourceUrlRow&gt;**](AmICitedSourceUrlRow.md) |  | [default to undefined]
**mix** | **{ [key: string]: { [key: string]: Array&lt;number&gt;; }; }** |  | [optional] [default to undefined]
**weekly_cadence** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedSourcesMetricsResponse } from 'flowhunt';

const instance: AmICitedSourcesMetricsResponse = {
    workspace_id,
    domain_id,
    domain_name,
    brand_name,
    range,
    stats,
    providers,
    dates,
    provider_series,
    domain_series,
    url_series,
    domains,
    urls,
    mix,
    weekly_cadence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
