# AmICitedInstagramReportResponse

The window, the one before it, its days, and how complete it is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**account_id** | **string** |  | [optional] [default to undefined]
**username** | **string** |  | [optional] [default to undefined]
**followers_count** | **number** |  | [optional] [default to undefined]
**current** | [**InstagramPeriodResponse**](InstagramPeriodResponse.md) |  | [default to undefined]
**previous** | [**InstagramPeriodResponse**](InstagramPeriodResponse.md) |  | [default to undefined]
**days** | [**Array&lt;InstagramDayResponse&gt;**](InstagramDayResponse.md) |  | [default to undefined]
**stored_days** | **number** |  | [default to undefined]
**window_days** | **number** |  | [default to undefined]
**sync_state** | **string** |  | [optional] [default to undefined]
**last_error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedInstagramReportResponse } from 'flowhunt';

const instance: AmICitedInstagramReportResponse = {
    account_id,
    username,
    followers_count,
    current,
    previous,
    days,
    stored_days,
    window_days,
    sync_state,
    last_error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
