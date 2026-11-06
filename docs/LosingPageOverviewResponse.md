# LosingPageOverviewResponse

Serialize one declining page and nearby annotations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  | [default to undefined]
**current_clicks** | **number** |  | [default to undefined]
**previous_clicks** | **number** |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]
**delta_percent** | **number** |  | [optional] [default to undefined]
**annotations** | [**Array&lt;AnnotationOverviewResponse&gt;**](AnnotationOverviewResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LosingPageOverviewResponse } from 'flowhunt';

const instance: LosingPageOverviewResponse = {
    page,
    current_clicks,
    previous_clicks,
    delta_clicks,
    delta_percent,
    annotations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
