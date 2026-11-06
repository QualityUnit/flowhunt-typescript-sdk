# AdDeliveryMetricsResponse

Summed delivery metrics and their ratios, the same for every ad platform.  Meta and LinkedIn performance and campaign reports carry these nine fields; only the filter-options shape and the row label differ between them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**link_clicks** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**conversion_value_micros** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**cpc_micros** | **number** |  | [default to undefined]
**cpa_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AdDeliveryMetricsResponse } from 'flowhunt';

const instance: AdDeliveryMetricsResponse = {
    spend_micros,
    impressions,
    clicks,
    link_clicks,
    conversions,
    conversion_value_micros,
    ctr,
    cpc_micros,
    cpa_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
