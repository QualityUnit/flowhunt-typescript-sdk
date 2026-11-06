# AmICitedMetaScalingResponse

Add an optional independently analyzed baseline window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**attribution_basis** | **string** |  | [default to undefined]
**spend_tiers** | [**Array&lt;MetaScalingSpendTierResponse&gt;**](MetaScalingSpendTierResponse.md) |  | [default to undefined]
**marginal_cac** | [**Array&lt;MetaScalingMarginalCacResponse&gt;**](MetaScalingMarginalCacResponse.md) |  | [default to undefined]
**scale_steps** | [**Array&lt;MetaScalingStepResponse&gt;**](MetaScalingStepResponse.md) |  | [default to undefined]
**customer_value_by_spend_tier** | [**Array&lt;MetaScalingCustomerValueResponse&gt;**](MetaScalingCustomerValueResponse.md) |  | [default to undefined]
**mature_ltv_curve** | [**Array&lt;MetaScalingLtvPointResponse&gt;**](MetaScalingLtvPointResponse.md) |  | [default to undefined]
**spend_corridor** | [**MetaScalingSpendCorridorResponse**](MetaScalingSpendCorridorResponse.md) |  | [default to undefined]
**current_spend** | [**MetaScalingCurrentSpendResponse**](MetaScalingCurrentSpendResponse.md) |  | [default to undefined]
**cac_ceilings** | [**MetaScalingCacCeilingsResponse**](MetaScalingCacCeilingsResponse.md) |  | [default to undefined]
**profit_deltas** | [**Array&lt;MetaScalingProfitDeltaResponse&gt;**](MetaScalingProfitDeltaResponse.md) |  | [default to undefined]
**account_action** | [**MetaScalingAccountActionResponse**](MetaScalingAccountActionResponse.md) |  | [default to undefined]
**summary** | [**MetaScalingSummaryResponse**](MetaScalingSummaryResponse.md) |  | [default to undefined]
**comparison** | [**MetaScalingPayloadResponse**](MetaScalingPayloadResponse.md) |  | [optional] [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedMetaScalingResponse } from 'flowhunt';

const instance: AmICitedMetaScalingResponse = {
    availability_reason,
    currency_code,
    attribution_basis,
    spend_tiers,
    marginal_cac,
    scale_steps,
    customer_value_by_spend_tier,
    mature_ltv_curve,
    spend_corridor,
    current_spend,
    cac_ceilings,
    profit_deltas,
    account_action,
    summary,
    comparison,
    filter_options,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
