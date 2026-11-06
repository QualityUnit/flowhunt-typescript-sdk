# MetaScalingSummaryResponse

The scaling verdict, with both sides of the comparison it rests on.  `verdict` is `unavailable` rather than `hold` when either marginal CAC or mature contribution is missing: \"we cannot tell\" and \"do not scale\" are different answers and only one of them is a recommendation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**current_spend_tier** | **string** |  | [default to undefined]
**marginal_cac_micros** | **number** |  | [default to undefined]
**mature_contribution_ltv_micros** | **number** |  | [default to undefined]
**headroom_micros** | **number** |  | [default to undefined]
**verdict** | **string** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**observation_count** | **number** |  | [default to undefined]

## Example

```typescript
import { MetaScalingSummaryResponse } from 'flowhunt';

const instance: MetaScalingSummaryResponse = {
    current_spend_tier,
    marginal_cac_micros,
    mature_contribution_ltv_micros,
    headroom_micros,
    verdict,
    unavailable_reason,
    observation_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
