# AmICitedEshopSegmentGroupRequestPredicatesInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] [default to undefined]
**predicates** | [**Array&lt;AmICitedEshopSegmentGroupRequestPredicatesInner&gt;**](AmICitedEshopSegmentGroupRequestPredicatesInner.md) | At least one condition: an empty group would select the entire customer base under a name that promises otherwise. | [default to undefined]
**field** | **string** | A column of the customer segment mart. Validated against the mart\&#39;s own column list -- anything else is rejected, never ignored, because a dropped condition silently widens the segment. | [default to undefined]
**operator** | [**SegmentRuleOperator**](SegmentRuleOperator.md) |  | [default to undefined]
**value** | [**Value1**](Value1.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentGroupRequestPredicatesInner } from 'flowhunt';

const instance: AmICitedEshopSegmentGroupRequestPredicatesInner = {
    combinator,
    predicates,
    field,
    operator,
    value,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
