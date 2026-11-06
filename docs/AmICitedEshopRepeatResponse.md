# AmICitedEshopRepeatResponse

The repeat-purchase group, for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_frequency** | [**Array&lt;AmICitedOrderFrequencyBucket&gt;**](AmICitedOrderFrequencyBucket.md) |  | [default to undefined]
**gap_distribution** | [**Array&lt;AmICitedGapBucket&gt;**](AmICitedGapBucket.md) |  | [default to undefined]
**transitions** | [**Array&lt;AmICitedTransitionTiming&gt;**](AmICitedTransitionTiming.md) |  | [default to undefined]
**follow_up_orders** | **number** | Orders placed the same or the next calendar day after the customer\&#39;s previous order. Left out of the gaps and transitions unless follow-ups were asked for, and the orders after them renumbered, so a customer\&#39;s first real repeat is always their 1 -&gt; 2 transition. | [default to undefined]
**comparison_transitions** | [**Array&lt;AmICitedTransitionTiming&gt;**](AmICitedTransitionTiming.md) | The same transitions over the comparison window. Empty when no comparison window was supplied. | [default to undefined]
**trailing_year_transitions** | [**Array&lt;AmICitedTransitionTiming&gt;**](AmICitedTransitionTiming.md) | The same transitions over the 365 days ending on the window\&#39;s last day, counting only gaps no longer than the window, since the window cannot see a longer one. Empty when the window spans a year or more, which already holds the trailing year. | [default to undefined]
**time_to_nth** | [**Array&lt;AmICitedTimeToNth&gt;**](AmICitedTimeToNth.md) |  | [default to undefined]
**value_by_sequence** | [**Array&lt;AmICitedValueBySequence&gt;**](AmICitedValueBySequence.md) |  | [default to undefined]
**order_size_mix** | [**Array&lt;AmICitedOrderSizeBucket&gt;**](AmICitedOrderSizeBucket.md) |  | [default to undefined]
**concentration** | [**Array&lt;AmICitedConcentrationPoint&gt;**](AmICitedConcentrationPoint.md) |  | [default to undefined]
**monthly_revenue_split** | [**Array&lt;AmICitedMonthlyRevenueSplit&gt;**](AmICitedMonthlyRevenueSplit.md) |  | [default to undefined]
**weekly_returning_share** | [**Array&lt;AmICitedWeeklyReturningShare&gt;**](AmICitedWeeklyReturningShare.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopRepeatResponse } from 'flowhunt';

const instance: AmICitedEshopRepeatResponse = {
    order_frequency,
    gap_distribution,
    transitions,
    follow_up_orders,
    comparison_transitions,
    trailing_year_transitions,
    time_to_nth,
    value_by_sequence,
    order_size_mix,
    concentration,
    monthly_revenue_split,
    weekly_returning_share,
    currency_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
