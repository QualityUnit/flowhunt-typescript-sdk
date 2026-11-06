# AmICitedEshopSegmentGroupRequest

A group of conditions, combined with \'and\' or \'or\'.  A group\'s children may themselves be groups, which is what makes \"A and (B or C)\" expressible. How deep that may go is bounded server-side rather than here: a recursive Pydantic model has no depth to declare, and the bound has to hold for a stored rule as well as for a request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**combinator** | [**SegmentRuleCombinator**](SegmentRuleCombinator.md) |  | [optional] [default to undefined]
**predicates** | [**Array&lt;AmICitedEshopSegmentGroupRequestPredicatesInner&gt;**](AmICitedEshopSegmentGroupRequestPredicatesInner.md) | At least one condition: an empty group would select the entire customer base under a name that promises otherwise. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentGroupRequest } from 'flowhunt';

const instance: AmICitedEshopSegmentGroupRequest = {
    combinator,
    predicates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
