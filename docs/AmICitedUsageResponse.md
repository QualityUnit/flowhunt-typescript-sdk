# AmICitedUsageResponse

Plan, billing mode and per-feature usage for the current monthly period.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**plan** | [**SubscriptionPlan**](SubscriptionPlan.md) |  | [default to undefined]
**billing_mode** | **string** |  | [default to undefined]
**period_start** | **string** |  | [default to undefined]
**period_end** | **string** |  | [default to undefined]
**features** | [**Array&lt;AmICitedUsageFeatureResponse&gt;**](AmICitedUsageFeatureResponse.md) |  | [default to undefined]
**credit_spend** | [**AmICitedCreditSpendResponse**](AmICitedCreditSpendResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedUsageResponse } from 'flowhunt';

const instance: AmICitedUsageResponse = {
    plan,
    billing_mode,
    period_start,
    period_end,
    features,
    credit_spend,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
