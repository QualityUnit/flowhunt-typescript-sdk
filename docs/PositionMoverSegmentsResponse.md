# PositionMoverSegmentsResponse

Single-axis segment aggregate for one entity grain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | [default to undefined]
**axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | [default to undefined]
**country_limit** | **number** |  | [default to undefined]
**filter_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | [default to undefined]
**filter_value** | **string** |  | [default to undefined]
**segments** | [**Array&lt;PositionMoverSegmentMetricsResponse&gt;**](PositionMoverSegmentMetricsResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PositionMoverSegmentsResponse } from 'flowhunt';

const instance: PositionMoverSegmentsResponse = {
    grain,
    axis,
    country_limit,
    filter_axis,
    filter_value,
    segments,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
