# CannibalizationDetailResponse

Everything known about one query\'s competing URLs.  ``query`` is null when that query has no competition in the window, which a stale link or a shortened date range both produce.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | [**WarehousePlatform**](WarehousePlatform.md) |  | [default to undefined]
**date_range** | [**CannibalizationDateRangeResponse**](CannibalizationDateRangeResponse.md) |  | [default to undefined]
**query** | [**CannibalizationQueryResponse**](CannibalizationQueryResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CannibalizationDetailResponse } from 'flowhunt';

const instance: CannibalizationDetailResponse = {
    platform,
    date_range,
    query,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
