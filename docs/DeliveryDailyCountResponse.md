# DeliveryDailyCountResponse

One day of dispatch outcomes, for the history console\'s chart.  Quiet days arrive as rows of zeroes, so the chart\'s time axis covers the real span of the data rather than compressing it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **string** |  | [default to undefined]
**sent** | **number** |  | [optional] [default to 0]
**failed** | **number** |  | [optional] [default to 0]
**suppressed** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { DeliveryDailyCountResponse } from 'flowhunt';

const instance: DeliveryDailyCountResponse = {
    day,
    sent,
    failed,
    suppressed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
