# AnnotationBehaviourResponse

Visitor behaviour on the annotation\'s page, directory or domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** | Whether Microsoft Clarity is connected | [default to undefined]
**event_date** | **string** |  | [default to undefined]
**scope_type** | **string** |  | [default to undefined]
**scope_value** | **string** |  | [default to undefined]
**baseline_start** | **string** |  | [default to undefined]
**baseline_end** | **string** |  | [default to undefined]
**post_start** | **string** |  | [optional] [default to undefined]
**post_end** | **string** |  | [optional] [default to undefined]
**baseline_days_stored** | **number** | Days with Clarity data before the change | [optional] [default to 0]
**post_days_stored** | **number** | Days with Clarity data since the change | [optional] [default to 0]
**metrics** | [**Array&lt;AnnotationBehaviourMetricResponse&gt;**](AnnotationBehaviourMetricResponse.md) |  | [default to undefined]

## Example

```typescript
import { AnnotationBehaviourResponse } from 'flowhunt';

const instance: AnnotationBehaviourResponse = {
    connected,
    event_date,
    scope_type,
    scope_value,
    baseline_start,
    baseline_end,
    post_start,
    post_end,
    baseline_days_stored,
    post_days_stored,
    metrics,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
