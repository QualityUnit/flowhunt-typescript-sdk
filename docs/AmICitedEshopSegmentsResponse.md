# AmICitedEshopSegmentsResponse

Segment economics and the campaign plan derived from them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**segments** | [**Array&lt;AmICitedEshopSegmentPlan&gt;**](AmICitedEshopSegmentPlan.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**recency_threshold_days** | **number** |  | [optional] [default to undefined]
**median_aov_micros** | **number** |  | [optional] [default to undefined]
**segment_by** | **string** | The axis these labels were cut on -- the same value the &#x60;segment_by&#x60; query parameter accepts, echoed back rather than assumed by the page. | [default to undefined]
**axis_title** | **string** | This axis\&#39;s short name, for the page header. | [default to undefined]
**axis_question** | **string** | The question this axis answers, sourced from the axis\&#39;s own registry rather than duplicated here as a string literal. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentsResponse } from 'flowhunt';

const instance: AmICitedEshopSegmentsResponse = {
    segments,
    currency_code,
    recency_threshold_days,
    median_aov_micros,
    segment_by,
    axis_title,
    axis_question,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
