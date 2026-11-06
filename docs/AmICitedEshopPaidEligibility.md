# AmICitedEshopPaidEligibility

Whether measured entry-product contribution safely covers paid CAC.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**first_product_key** | **string** |  | [default to undefined]
**product_name** | **string** |  | [default to undefined]
**product_url** | **string** |  | [default to undefined]
**entry_customers** | **number** |  | [default to undefined]
**matured_customers** | **number** |  | [default to undefined]
**direct_contribution_per_customer_micros** | **number** |  | [default to undefined]
**contribution_ltv_per_customer_micros** | **number** |  | [default to undefined]
**downstream_contribution_per_customer_micros** | **number** |  | [default to undefined]
**safe_acquisition_cost_micros** | **number** |  | [default to undefined]
**acquisition_cost_micros** | **number** |  | [default to undefined]
**verdict** | **string** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopPaidEligibility } from 'flowhunt';

const instance: AmICitedEshopPaidEligibility = {
    first_product_key,
    product_name,
    product_url,
    entry_customers,
    matured_customers,
    direct_contribution_per_customer_micros,
    contribution_ltv_per_customer_micros,
    downstream_contribution_per_customer_micros,
    safe_acquisition_cost_micros,
    acquisition_cost_micros,
    verdict,
    unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
