# PositionMoversResponse

Paged points plus a total within the bounded candidate set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | [default to undefined]
**date_range** | [**PositionMoversDateRangeResponse**](PositionMoversDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**PositionMoversDateRangeResponse**](PositionMoversDateRangeResponse.md) |  | [default to undefined]
**points** | [**Array&lt;PositionMoverPointResponse&gt;**](PositionMoverPointResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**entered_count** | **number** |  | [default to undefined]
**left_count** | **number** |  | [default to undefined]

## Example

```typescript
import { PositionMoversResponse } from 'flowhunt';

const instance: PositionMoversResponse = {
    grain,
    date_range,
    comparison_date_range,
    points,
    total,
    entered_count,
    left_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
