# AmICitedUnifiedPagesResponse

One paginated page-grain report with explicit currency metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedUnifiedPagesDateRangeResponse**](AmICitedUnifiedPagesDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedUnifiedPagesDateRangeResponse**](AmICitedUnifiedPagesDateRangeResponse.md) |  | [optional] [default to undefined]
**platforms** | [**Array&lt;AmICitedUnifiedPagesPlatformResponse&gt;**](AmICitedUnifiedPagesPlatformResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedUnifiedPageResponse&gt;**](AmICitedUnifiedPageResponse.md) |  | [optional] [default to undefined]
**comparison_items** | [**Array&lt;AmICitedUnifiedPageResponse&gt;**](AmICitedUnifiedPageResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**currencies** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**mixed_currencies** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedUnifiedPagesResponse } from 'flowhunt';

const instance: AmICitedUnifiedPagesResponse = {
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
