# PositionMoverCrossingResponse

Cross-tab movement aggregate keyed by explicit row and column axes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | [default to undefined]
**row_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | [default to undefined]
**column_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | [default to undefined]
**country_limit** | **number** |  | [default to undefined]
**filter_axis** | [**PositionMoverSegmentAxis**](PositionMoverSegmentAxis.md) |  | [default to undefined]
**filter_value** | **string** |  | [default to undefined]
**cells** | [**Array&lt;PositionMoverCrossingCellResponse&gt;**](PositionMoverCrossingCellResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PositionMoverCrossingResponse } from 'flowhunt';

const instance: PositionMoverCrossingResponse = {
    grain,
    row_axis,
    column_axis,
    country_limit,
    filter_axis,
    filter_value,
    cells,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
