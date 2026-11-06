# PositionMoversCountsResponse

Count-only summary for one entity grain and explicit comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | [default to undefined]
**improved_count** | **number** |  | [default to undefined]
**worsened_count** | **number** |  | [default to undefined]
**unchanged_count** | **number** |  | [default to undefined]
**entered_count** | **number** |  | [default to undefined]
**left_count** | **number** |  | [default to undefined]

## Example

```typescript
import { PositionMoversCountsResponse } from 'flowhunt';

const instance: PositionMoversCountsResponse = {
    grain,
    improved_count,
    worsened_count,
    unchanged_count,
    entered_count,
    left_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
