# AmICitedContentChangeKeywordsResponse

What one changed page ranked for either side of its change.  ``after_keywords`` is null until the after window is complete. ``gained`` and ``lost`` are capped, largest by impressions first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**page** | **string** |  | [default to undefined]
**changed_on** | **string** |  | [default to undefined]
**impact_days** | **number** |  | [default to undefined]
**before_keywords** | **number** |  | [optional] [default to 0]
**after_keywords** | **number** |  | [optional] [default to undefined]
**days** | [**Array&lt;AmICitedContentChangeKeywordDayResponse&gt;**](AmICitedContentChangeKeywordDayResponse.md) |  | [optional] [default to undefined]
**gained** | [**Array&lt;AmICitedContentChangeKeywordResponse&gt;**](AmICitedContentChangeKeywordResponse.md) |  | [optional] [default to undefined]
**lost** | [**Array&lt;AmICitedContentChangeKeywordResponse&gt;**](AmICitedContentChangeKeywordResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedContentChangeKeywordsResponse } from 'flowhunt';

const instance: AmICitedContentChangeKeywordsResponse = {
    page,
    changed_on,
    impact_days,
    before_keywords,
    after_keywords,
    days,
    gained,
    lost,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
