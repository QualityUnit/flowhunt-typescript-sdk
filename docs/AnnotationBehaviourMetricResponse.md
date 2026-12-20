# AnnotationBehaviourMetricResponse

One Microsoft Clarity metric before and after the change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric_key** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**unit** | **string** | count, ratio (0-1) or milliseconds | [default to undefined]
**higher_is_better** | **boolean** |  | [default to undefined]
**baseline** | **string** |  | [optional] [default to undefined]
**post** | **string** |  | [optional] [default to undefined]
**delta_percent** | **string** |  | [optional] [default to undefined]
**net_delta_percent** | **string** |  | [optional] [default to undefined]
**daily** | [**Array&lt;AnnotationBehaviourDailyResponse&gt;**](AnnotationBehaviourDailyResponse.md) |  | [default to undefined]

## Example

```typescript
import { AnnotationBehaviourMetricResponse } from 'flowhunt';

const instance: AnnotationBehaviourMetricResponse = {
    metric_key,
    label,
    unit,
    higher_is_better,
    baseline,
    post,
    delta_percent,
    net_delta_percent,
    daily,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
