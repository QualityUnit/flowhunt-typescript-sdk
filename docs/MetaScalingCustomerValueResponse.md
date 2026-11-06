# MetaScalingCustomerValueResponse

What customers first seen in a tier were worth, at equal cohort age.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tier** | **string** |  | [default to undefined]
**customer_count** | **number** |  | [default to undefined]
**maturity_months** | **number** |  | [default to undefined]
**contribution_ltv_micros** | **number** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**is_representative** | **boolean** |  | [default to undefined]

## Example

```typescript
import { MetaScalingCustomerValueResponse } from 'flowhunt';

const instance: MetaScalingCustomerValueResponse = {
    tier,
    customer_count,
    maturity_months,
    contribution_ltv_micros,
    unavailable_reason,
    is_representative,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
