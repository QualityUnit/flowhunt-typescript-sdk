# AmICitedIndexBloatRowResponse

One URL on one engine that earns nothing, or stopped being shown.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  | [default to undefined]
**page_dirpath** | **string** |  | [default to undefined]
**platform** | **string** |  | [default to undefined]
**state** | **string** |  | [default to undefined]
**reason** | **string** |  | [optional] [default to undefined]
**recommendation** | **string** |  | [default to undefined]
**window_clicks** | **number** |  | [default to undefined]
**window_impressions** | **number** |  | [default to undefined]
**window_position** | **number** |  | [optional] [default to undefined]
**lifetime_clicks** | **number** |  | [default to undefined]
**lifetime_impressions** | **number** |  | [default to undefined]
**first_seen** | **string** |  | [optional] [default to undefined]
**last_seen** | **string** |  | [optional] [default to undefined]
**last_click_date** | **string** |  | [optional] [default to undefined]
**page_window_clicks** | **number** |  | [optional] [default to 0]
**page_lifetime_clicks** | **number** |  | [optional] [default to 0]
**index_verdict** | [**AmICitedIndexBloatVerdictResponse**](AmICitedIndexBloatVerdictResponse.md) |  | [optional] [default to undefined]
**sitemap** | [**AmICitedIndexBloatSitemapResponse**](AmICitedIndexBloatSitemapResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedIndexBloatRowResponse } from 'flowhunt';

const instance: AmICitedIndexBloatRowResponse = {
    page,
    page_dirpath,
    platform,
    state,
    reason,
    recommendation,
    window_clicks,
    window_impressions,
    window_position,
    lifetime_clicks,
    lifetime_impressions,
    first_seen,
    last_seen,
    last_click_date,
    page_window_clicks,
    page_lifetime_clicks,
    index_verdict,
    sitemap,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
