# PositionMoverDailyCountsResponse

Day-over-day movement series for one entity grain and one window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | [default to undefined]
**days** | [**Array&lt;PositionMoverDailyMovementResponse&gt;**](PositionMoverDailyMovementResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PositionMoverDailyCountsResponse } from 'flowhunt';

const instance: PositionMoverDailyCountsResponse = {
    grain,
    days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
