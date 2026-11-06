# CannibalizationTrendResponse

The daily counts behind the report\'s chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**WarehousePlatform**](WarehousePlatform.md) |  | [default to undefined]
**date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | [default to undefined]
**days** | [**Array&lt;CannibalizationDayCountResponse&gt;**](CannibalizationDayCountResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CannibalizationTrendResponse } from 'flowhunt';

const instance: CannibalizationTrendResponse = {
    platform,
    date_range,
    days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
