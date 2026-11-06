# GSCCountryInsightsResponse

Market insights, the country × device matrix and the shop\'s orders.  `shop_connected` is null when the reader may not see shop data, false when no shop is connected to the domain. `country_orders` is null unless a connected shop has imported orders; a country absent from a non-null list sold nothing over the window. Money is in `currency_code`, the domain\'s reporting currency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**freshness** | [**OrganicReportFreshnessResponse**](OrganicReportFreshnessResponse.md) |  | [optional] [default to undefined]
**ctr_curve** | **string** |  | [optional] [default to undefined]
**provisional** | **boolean** |  | [optional] [default to false]
**insights** | [**Array&lt;GSCCountryInsightResponse&gt;**](GSCCountryInsightResponse.md) |  | [default to undefined]
**country_devices** | [**Array&lt;GSCCountryDeviceRowResponse&gt;**](GSCCountryDeviceRowResponse.md) |  | [default to undefined]
**shop_connected** | **boolean** |  | [optional] [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**country_orders** | [**Array&lt;GSCCountryOrdersResponse&gt;**](GSCCountryOrdersResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { GSCCountryInsightsResponse } from 'flowhunt';

const instance: GSCCountryInsightsResponse = {
    freshness,
    ctr_curve,
    provisional,
    insights,
    country_devices,
    shop_connected,
    currency_code,
    country_orders,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
