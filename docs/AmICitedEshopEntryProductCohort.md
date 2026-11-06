# AmICitedEshopEntryProductCohort

Customers who all started with the same product, and what they became.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_product_key** | **string** |  | [default to undefined]
**product_name** | **string** |  | [default to undefined]
**product_url** | **string** | The shop\&#39;s page for the product, empty when the catalogue has none. | [optional] [default to '']
**cohort_size** | **number** |  | [default to undefined]
**low_sample** | **boolean** | True when fewer customers were acquired than minimum_sample_size. | [default to undefined]
**reached_second** | **number** |  | [default to undefined]
**reached_third** | **number** |  | [default to undefined]
**lifetime_revenue_micros** | **number** |  | [default to undefined]
**lifetime_cm2_micros** | **number** |  | [default to undefined]
**reached_second_share** | **number** |  | [default to undefined]
**reached_second_share_low** | **number** |  | [default to undefined]
**reached_second_share_high** | **number** |  | [default to undefined]
**reached_third_share** | **number** |  | [default to undefined]
**avg_lifetime_revenue_micros** | **number** |  | [default to undefined]
**avg_lifetime_cm2_micros** | **number** |  | [default to undefined]
**avg_orders_per_customer** | **number** |  | [default to undefined]
**median_days_between_orders** | **number** |  | [default to undefined]
**median_days_between_orders_sample_size** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopEntryProductCohort } from 'flowhunt';

const instance: AmICitedEshopEntryProductCohort = {
    first_product_key,
    product_name,
    product_url,
    cohort_size,
    low_sample,
    reached_second,
    reached_third,
    lifetime_revenue_micros,
    lifetime_cm2_micros,
    reached_second_share,
    reached_second_share_low,
    reached_second_share_high,
    reached_third_share,
    avg_lifetime_revenue_micros,
    avg_lifetime_cm2_micros,
    avg_orders_per_customer,
    median_days_between_orders,
    median_days_between_orders_sample_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
