# AmICitedEshopPageEconomicsResponse

Pages and directories for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pages** | [**Array&lt;AmICitedEshopPageEconomics&gt;**](AmICitedEshopPageEconomics.md) |  | [default to undefined]
**directories** | [**Array&lt;AmICitedEshopPageEconomics&gt;**](AmICitedEshopPageEconomics.md) |  | [default to undefined]
**has_paid_data** | **boolean** | False means no paid platform reported this domain at all — which is not the same as having advertised and spent nothing. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**attributed_revenue_micros** | **number** | Revenue the pages below account for. Lower than the total whenever a product sold without a catalogue URL to place it on. | [default to undefined]
**total_revenue_micros** | **number** | All product revenue in the window, so a reader can see what share of the shop this report can speak for. | [default to undefined]

## Example

```typescript
import { AmICitedEshopPageEconomicsResponse } from 'flowhunt';

const instance: AmICitedEshopPageEconomicsResponse = {
    pages,
    directories,
    has_paid_data,
    currency_code,
    attributed_revenue_micros,
    total_revenue_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
