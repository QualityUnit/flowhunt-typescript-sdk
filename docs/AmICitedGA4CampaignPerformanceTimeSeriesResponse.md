# AmICitedGA4CampaignPerformanceTimeSeriesResponse

Connection, health, currency, and daily campaign observations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** |  | [default to undefined]
**has_data** | **boolean** |  | [default to undefined]
**reporting_currency_code** | **string** |  | [default to undefined]
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | [default to undefined]
**items** | [**Array&lt;AmICitedGA4CampaignPerformanceTimeSeriesPointResponse&gt;**](AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedGA4CampaignPerformanceTimeSeriesResponse } from 'flowhunt';

const instance: AmICitedGA4CampaignPerformanceTimeSeriesResponse = {
    connected,
    has_data,
    reporting_currency_code,
    health,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
