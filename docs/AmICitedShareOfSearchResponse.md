# AmICitedShareOfSearchResponse

Platform/channel traffic series and their report metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedShareOfSearchDateRangeResponse**](AmICitedShareOfSearchDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedShareOfSearchDateRangeResponse**](AmICitedShareOfSearchDateRangeResponse.md) |  | [optional] [default to undefined]
**platforms** | [**Array&lt;AmICitedShareOfSearchPlatformResponse&gt;**](AmICitedShareOfSearchPlatformResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedShareOfSearchSeriesResponse&gt;**](AmICitedShareOfSearchSeriesResponse.md) |  | [optional] [default to undefined]
**comparison_items** | [**Array&lt;AmICitedShareOfSearchSeriesResponse&gt;**](AmICitedShareOfSearchSeriesResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**currencies** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**mixed_currencies** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedShareOfSearchResponse } from 'flowhunt';

const instance: AmICitedShareOfSearchResponse = {
    date_range,
    comparison_date_range,
    platforms,
    items,
    comparison_items,
    total,
    currencies,
    mixed_currencies,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
