# AmICitedContributionLadder

Revenue down to company profit for the whole window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**revenue_micros** | **number** |  | [default to undefined]
**steps** | [**Array&lt;AmICitedContributionStep&gt;**](AmICitedContributionStep.md) |  | [default to undefined]
**company_profit_micros** | **number** |  | [default to undefined]
**reconciles** | **boolean** | Whether the listed costs and profit account for the whole of revenue. | [default to undefined]
**cost_covered_revenue_micros** | **number** | Goods revenue whose purchase price was measured. | [default to undefined]
**cost_estimated_revenue_micros** | **number** | Goods revenue whose cost was estimated from the assumed margin. | [default to undefined]
**cost_missing_revenue_micros** | **number** | Goods revenue with no purchase price. It is left out of product cost and shown as its own step. | [default to undefined]

## Example

```typescript
import { AmICitedContributionLadder } from 'flowhunt';

const instance: AmICitedContributionLadder = {
    revenue_micros,
    steps,
    company_profit_micros,
    reconciles,
    cost_covered_revenue_micros,
    cost_estimated_revenue_micros,
    cost_missing_revenue_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
