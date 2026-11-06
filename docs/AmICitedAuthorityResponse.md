# AmICitedAuthorityResponse

The domain, its pages and its competitors, one authority row each.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedAuthorityDateRangeResponse**](AmICitedAuthorityDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedAuthorityDateRangeResponse**](AmICitedAuthorityDateRangeResponse.md) |  | [optional] [default to undefined]
**state** | [**AuthorityState**](AuthorityState.md) |  | [default to undefined]
**last_refreshed_at** | **string** |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedAuthorityRowResponse&gt;**](AmICitedAuthorityRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**history** | [**Array&lt;AmICitedAuthorityHistoryPointResponse&gt;**](AmICitedAuthorityHistoryPointResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAuthorityResponse } from 'flowhunt';

const instance: AmICitedAuthorityResponse = {
    date_range,
    comparison_date_range,
    state,
    last_refreshed_at,
    items,
    total,
    history,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
