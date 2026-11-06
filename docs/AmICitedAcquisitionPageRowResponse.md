# AmICitedAcquisitionPageRowResponse

One entry URL\'s acquired cohort and what that cohort did afterwards.  The three money columns are never added together. `purchase_value_micros` is what purchases brought in, `event_value_micros` is the value other measured conversions carried, and `estimated_value_micros` is what the operator configured a conversion to be worth. A `40` lead estimate beside a `200` purchase is two figures, not `240`.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**landing_page_url** | **string** |  | [default to undefined]
**channel** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**medium** | **string** |  | [default to undefined]
**acquired_visitors** | **number** |  | [default to undefined]
**purchasers** | **number** |  | [default to undefined]
**purchases** | **number** |  | [default to undefined]
**purchase_value_micros** | **number** |  | [default to undefined]
**converting_visitors** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**event_value_micros** | **number** |  | [default to undefined]
**estimated_conversions** | **number** |  | [default to undefined]
**estimated_value_micros** | **number** |  | [default to undefined]
**purchaser_rate** | **number** |  | [default to undefined]
**revenue_per_acquired_visitor_micros** | **number** |  | [default to undefined]
**unpriced_value_currencies** | **Array&lt;string | null&gt;** |  | [default to undefined]

## Example

```typescript
import { AmICitedAcquisitionPageRowResponse } from 'flowhunt';

const instance: AmICitedAcquisitionPageRowResponse = {
    landing_page_url,
    channel,
    source,
    medium,
    acquired_visitors,
    purchasers,
    purchases,
    purchase_value_micros,
    converting_visitors,
    conversions,
    event_value_micros,
    estimated_conversions,
    estimated_value_micros,
    purchaser_rate,
    revenue_per_acquired_visitor_micros,
    unpriced_value_currencies,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
