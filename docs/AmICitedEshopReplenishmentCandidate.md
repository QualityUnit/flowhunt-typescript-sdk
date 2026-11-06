# AmICitedEshopReplenishmentCandidate

One customer x product pair whose own cadence says they are due now.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **string** |  | [default to undefined]
**customer_name** | **string** |  | [default to undefined]
**product_key** | **string** |  | [default to undefined]
**product_name** | **string** |  | [default to undefined]
**purchases** | **number** |  | [default to undefined]
**mean_interval_days** | **number** |  | [default to undefined]
**days_since_last** | **number** |  | [default to undefined]
**expected_value_micros** | **number** |  | [default to undefined]
**status** | **string** | &#x60;due&#x60; at the mean interval, &#x60;overdue&#x60; past 1.5x it. | [default to undefined]

## Example

```typescript
import { AmICitedEshopReplenishmentCandidate } from 'flowhunt';

const instance: AmICitedEshopReplenishmentCandidate = {
    customer_key,
    customer_name,
    product_key,
    product_name,
    purchases,
    mean_interval_days,
    days_since_last,
    expected_value_micros,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
