# CannibalizationUrlResponse

One competing URL\'s period metrics.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**impression_share** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**average_position** | **number** |  | [default to undefined]
**position_volatility** | **number** |  | [default to undefined]
**status** | [**CannibalizationStatus**](CannibalizationStatus.md) |  | [default to undefined]
**daily** | [**Array&lt;CannibalizationDailyResponse&gt;**](CannibalizationDailyResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CannibalizationUrlResponse } from 'flowhunt';

const instance: CannibalizationUrlResponse = {
    url,
    impressions,
    impression_share,
    clicks,
    ctr,
    average_position,
    position_volatility,
    status,
    daily,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
