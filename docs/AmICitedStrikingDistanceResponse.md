# AmICitedStrikingDistanceResponse

One page of striking-distance pages, ordered by priority by default.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedStrikingDistanceDateRangeResponse**](AmICitedStrikingDistanceDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedStrikingDistanceDateRangeResponse**](AmICitedStrikingDistanceDateRangeResponse.md) |  | [optional] [default to undefined]
**grain** | **string** |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**band** | [**AmICitedStrikingDistanceBandResponse**](AmICitedStrikingDistanceBandResponse.md) |  | [default to undefined]
**upside** | [**AmICitedStrikingDistanceUpsideResponse**](AmICitedStrikingDistanceUpsideResponse.md) |  | [default to undefined]
**items** | [**Array&lt;AmICitedStrikingDistancePageResponse&gt;**](AmICitedStrikingDistancePageResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedStrikingDistanceResponse } from 'flowhunt';

const instance: AmICitedStrikingDistanceResponse = {
    date_range,
    comparison_date_range,
    grain,
    platforms,
    band,
    upside,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
