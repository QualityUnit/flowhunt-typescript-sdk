# MetaScalingMarginalCacResponse

What the additional customers between two tiers cost, not the average.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_tier** | **string** |  | [default to undefined]
**to_tier** | **string** |  | [default to undefined]
**incremental_spend_micros** | **number** |  | [default to undefined]
**incremental_new_customers** | **number** |  | [default to undefined]
**marginal_cac_micros** | **number** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**is_representative** | **boolean** |  | [default to undefined]

## Example

```typescript
import { MetaScalingMarginalCacResponse } from 'flowhunt';

const instance: MetaScalingMarginalCacResponse = {
    from_tier,
    to_tier,
    incremental_spend_micros,
    incremental_new_customers,
    marginal_cac_micros,
    unavailable_reason,
    is_representative,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
