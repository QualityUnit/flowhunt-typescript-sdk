# GooglePPCDailyMetricsResponse

Paid metrics for one calendar day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**conversions_value** | **number** |  | [optional] [default to 0]
**average_cpc_micros** | **number** |  | [default to undefined]
**impression_share** | **number** |  | [optional] [default to 0]
**date** | **string** |  | [default to undefined]

## Example

```typescript
import { GooglePPCDailyMetricsResponse } from 'flowhunt';

const instance: GooglePPCDailyMetricsResponse = {
    impressions,
    clicks,
    cost_micros,
    currency_code,
    conversions,
    conversions_value,
    average_cpc_micros,
    impression_share,
    date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
