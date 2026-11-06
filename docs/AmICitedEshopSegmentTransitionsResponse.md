# AmICitedEshopSegmentTransitionsResponse

The migration matrix, and the two rulers its two ends were measured by.  A cell nobody falls in is absent rather than zero, so the grid is drawn from ``buckets`` and filled from ``transitions`` -- an absent cell is a fact about the shop, not a hole in the payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transitions** | [**Array&lt;AmICitedEshopSegmentTransition&gt;**](AmICitedEshopSegmentTransition.md) |  | [default to undefined]
**order_transition_times** | [**Array&lt;AmICitedEshopOrderTransitionTime&gt;**](AmICitedEshopOrderTransitionTime.md) | Observed pairs only. No row means nobody made that transition. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**as_of_before** | **string** | The comparison date every customer\&#39;s earlier bucket was recomputed as of. | [default to undefined]
**as_of_after** | **string** | The current date every customer\&#39;s later bucket was recomputed as of. | [default to undefined]
**buckets** | **Array&lt;string&gt;** | Every bucket appearing on either side, in this axis\&#39;s own display order, so both edges of the grid can be laid out before the cells are placed. | [default to undefined]
**acquired** | **number** | Customers who had not ordered at all as of the comparison date. | [default to undefined]
**moved** | **number** | Customers who now hold a different bucket. | [default to undefined]
**held** | **number** | Customers still in the bucket they were in. | [default to undefined]
**before_recency_threshold_days** | **number** |  | [optional] [default to undefined]
**after_recency_threshold_days** | **number** |  | [optional] [default to undefined]
**segment_by** | **string** | The axis these labels were cut on, echoed back rather than assumed by the page. | [default to undefined]
**axis_title** | **string** | This axis\&#39;s short name, for the page header. | [default to undefined]
**axis_question** | **string** | The question this axis answers, sourced from the axis\&#39;s own registry rather than duplicated here as a string literal. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentTransitionsResponse } from 'flowhunt';

const instance: AmICitedEshopSegmentTransitionsResponse = {
    transitions,
    order_transition_times,
    currency_code,
    as_of_before,
    as_of_after,
    buckets,
    acquired,
    moved,
    held,
    before_recency_threshold_days,
    after_recency_threshold_days,
    segment_by,
    axis_title,
    axis_question,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
