# AmICitedContributionStep

One layer of the ladder: what it cost, and what fraction of revenue that was.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**label** | **string** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**share_of_revenue** | **number** |  | [default to undefined]
**running_micros** | **number** | The contribution margin remaining once this step is taken out. | [default to undefined]
**unpriced** | **boolean** | True on the step for sales that have no purchase price. Its cost is a stand-in, not money the shop spent. | [default to undefined]
**share_of_goods_revenue** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedContributionStep } from 'flowhunt';

const instance: AmICitedContributionStep = {
    label,
    cost_micros,
    share_of_revenue,
    running_micros,
    unpriced,
    share_of_goods_revenue,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
