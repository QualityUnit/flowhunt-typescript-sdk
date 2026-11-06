# AmICitedEshopWeatherUplift

One weather bucket, against the same weekdays\' average.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | [**WeatherBucket**](WeatherBucket.md) |  | [default to undefined]
**days** | **number** | Trading days in this bucket. A thin bucket is reported, not hidden. | [default to undefined]
**revenue_uplift_micros** | **number** |  | [default to undefined]
**contribution_uplift_micros** | **number** |  | [default to undefined]
**orders_uplift** | **number** |  | [default to undefined]
**mean_revenue_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopWeatherUplift } from 'flowhunt';

const instance: AmICitedEshopWeatherUplift = {
    bucket,
    days,
    revenue_uplift_micros,
    contribution_uplift_micros,
    orders_uplift,
    mean_revenue_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
