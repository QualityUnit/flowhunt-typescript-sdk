# AnnotationProgressRowResponse

Pace, evidence, and optional projection for one future checkpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expectation_id** | **string** |  | [default to undefined]
**checkpoint_id** | **string** |  | [default to undefined]
**metric_key** | **string** |  | [default to undefined]
**metric_label** | **string** |  | [default to undefined]
**unit** | [**AppDomainAmicitedAnnotationsEnumsMetricUnit**](AppDomainAmicitedAnnotationsEnumsMetricUnit.md) |  | [default to undefined]
**channel** | [**AppDomainAmicitedAnnotationsEnumsMetricChannel**](AppDomainAmicitedAnnotationsEnumsMetricChannel.md) |  | [default to undefined]
**operator** | [**ExpectationOperator**](ExpectationOperator.md) |  | [default to undefined]
**target_type** | [**ExpectationTargetType**](ExpectationTargetType.md) |  | [default to undefined]
**target_value** | **string** |  | [default to undefined]
**condition** | **string** |  | [default to undefined]
**event_date** | **string** |  | [default to undefined]
**evaluate_on** | **string** |  | [default to undefined]
**days_elapsed** | **number** |  | [default to undefined]
**days_total** | **number** |  | [default to undefined]
**days_remaining** | **number** |  | [default to undefined]
**data_complete_to** | **string** |  | [default to undefined]
**baseline_start** | **string** |  | [default to undefined]
**baseline_end** | **string** |  | [default to undefined]
**series_start** | **string** |  | [default to undefined]
**checkpoints** | [**Array&lt;AnnotationProgressCheckpointResponse&gt;**](AnnotationProgressCheckpointResponse.md) |  | [default to undefined]
**baseline_value** | **string** |  | [optional] [default to undefined]
**current_value** | **string** |  | [optional] [default to undefined]
**current_delta_absolute** | **string** |  | [optional] [default to undefined]
**current_delta_percent** | **string** |  | [optional] [default to undefined]
**reference_delta_percent** | **string** |  | [optional] [default to undefined]
**net_delta_percent** | **string** |  | [optional] [default to undefined]
**required_delta_percent** | **string** |  | [optional] [default to undefined]
**pace_ratio** | **string** |  | [optional] [default to undefined]
**target_value_absolute** | **string** |  | [optional] [default to undefined]
**projection** | [**AnnotationProgressProjectionResponse**](AnnotationProgressProjectionResponse.md) |  | [optional] [default to undefined]
**projection_unavailable_reason** | **string** |  | [optional] [default to undefined]
**daily_series** | [**Array&lt;AnnotationProgressDailyPointResponse&gt;**](AnnotationProgressDailyPointResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationProgressRowResponse } from 'flowhunt';

const instance: AnnotationProgressRowResponse = {
    expectation_id,
    checkpoint_id,
    metric_key,
    metric_label,
    unit,
    channel,
    operator,
    target_type,
    target_value,
    condition,
    event_date,
    evaluate_on,
    days_elapsed,
    days_total,
    days_remaining,
    data_complete_to,
    baseline_start,
    baseline_end,
    series_start,
    checkpoints,
    baseline_value,
    current_value,
    current_delta_absolute,
    current_delta_percent,
    reference_delta_percent,
    net_delta_percent,
    required_delta_percent,
    pace_ratio,
    target_value_absolute,
    projection,
    projection_unavailable_reason,
    daily_series,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
