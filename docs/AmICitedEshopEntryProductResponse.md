# AmICitedEshopEntryProductResponse

The entry-product group for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**retention_by_entry_product** | [**Array&lt;AmICitedEshopEntryProductCohort&gt;**](AmICitedEshopEntryProductCohort.md) |  | [default to undefined]
**top_entry_products** | [**Array&lt;AmICitedEshopEntryProductCohort&gt;**](AmICitedEshopEntryProductCohort.md) | Ranked by repeat rate, capped at 20. | [default to undefined]
**time_to_second_order** | [**Array&lt;AmICitedEshopTimeToSecondOrder&gt;**](AmICitedEshopTimeToSecondOrder.md) |  | [default to undefined]
**entry_funnel** | [**AmICitedEshopEntryFunnel**](AmICitedEshopEntryFunnel.md) |  | [default to undefined]
**refill_timing** | [**AmICitedEshopRefillCohortTiming**](AmICitedEshopRefillCohortTiming.md) |  | [default to undefined]
**refill_buckets** | [**Array&lt;AmICitedEshopRefillBucket&gt;**](AmICitedEshopRefillBucket.md) |  | [default to undefined]
**paid_eligibility** | [**Array&lt;AmICitedEshopPaidEligibility&gt;**](AmICitedEshopPaidEligibility.md) |  | [default to undefined]
**same_item_repeat** | [**Array&lt;AmICitedEshopSameItemRepeat&gt;**](AmICitedEshopSameItemRepeat.md) |  | [default to undefined]
**purchase_frequency** | [**Array&lt;AmICitedEshopPurchaseFrequencyBucket&gt;**](AmICitedEshopPurchaseFrequencyBucket.md) |  | [default to undefined]
**earliest_covered_date** | **string** |  | [default to undefined]
**observation_end** | **string** |  | [default to undefined]
**minimum_cohort_size** | **number** |  | [default to undefined]
**minimum_sample_size** | **number** | Acquired customers an entry product needs before its repeat rate is ranked; smaller cohorts are listed after the ranked ones. | [default to undefined]
**entry_bucket_bounds_micros** | **Array&lt;number&gt;** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopEntryProductResponse } from 'flowhunt';

const instance: AmICitedEshopEntryProductResponse = {
    retention_by_entry_product,
    top_entry_products,
    time_to_second_order,
    entry_funnel,
    refill_timing,
    refill_buckets,
    paid_eligibility,
    same_item_repeat,
    purchase_frequency,
    earliest_covered_date,
    observation_end,
    minimum_cohort_size,
    minimum_sample_size,
    entry_bucket_bounds_micros,
    currency_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
