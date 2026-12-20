# InstagramPeriodResponse

One window\'s figures; a metric Meta never returned is null, not zero.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**summed** | [**{ [key: string]: SummedValue; }**](SummedValue.md) | Action counts summed over the window: views, total_interactions, likes, comments, shares, saves, replies, profile_links_taps, follows, unfollows | [default to undefined]
**daily_average** | [**{ [key: string]: AvgPositionsValue; }**](AvgPositionsValue.md) | Unique counts averaged per stored day, since unique people cannot be added up across days: reach, accounts_engaged | [default to undefined]
**followers_change** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { InstagramPeriodResponse } from 'flowhunt';

const instance: InstagramPeriodResponse = {
    summed,
    daily_average,
    followers_change,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
