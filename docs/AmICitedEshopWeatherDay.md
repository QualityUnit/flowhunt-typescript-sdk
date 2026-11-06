# AmICitedEshopWeatherDay

One day of the overlay: what the sky did and what the shop took.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**bucket** | [**WeatherBucket**](WeatherBucket.md) |  | [default to undefined]
**severity** | **number** |  | [default to undefined]
**temperature_mean_c** | **number** |  | [default to undefined]
**temperature_max_c** | **number** |  | [default to undefined]
**apparent_temperature_c** | **number** |  | [default to undefined]
**precipitation_mm** | **number** |  | [default to undefined]
**snowfall_cm** | **number** |  | [default to undefined]
**wind_max_kmh** | **number** |  | [default to undefined]
**wind_gusts_kmh** | **number** |  | [default to undefined]
**humidity_pct** | **number** |  | [default to undefined]
**cloud_cover_pct** | **number** |  | [default to undefined]
**sunshine_hours** | **number** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**cm2_micros** | **number** |  | [default to undefined]
**organic_clicks** | **number** |  | [optional] [default to undefined]
**paid_clicks** | **number** |  | [optional] [default to undefined]
**organic_impressions** | **number** |  | [optional] [default to undefined]
**paid_impressions** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopWeatherDay } from 'flowhunt';

const instance: AmICitedEshopWeatherDay = {
    date,
    bucket,
    severity,
    temperature_mean_c,
    temperature_max_c,
    apparent_temperature_c,
    precipitation_mm,
    snowfall_cm,
    wind_max_kmh,
    wind_gusts_kmh,
    humidity_pct,
    cloud_cover_pct,
    sunshine_hours,
    orders,
    revenue_net_micros,
    cm2_micros,
    organic_clicks,
    paid_clicks,
    organic_impressions,
    paid_impressions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
