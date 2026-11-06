# AmICitedIndexBloatTimelineResponse

The sitemap zero-impressions timeline, one point per day per engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedIndexBloatDateRangeResponse**](AmICitedIndexBloatDateRangeResponse.md) |  | [default to undefined]
**directory** | **string** |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**points** | [**Array&lt;AmICitedIndexBloatTimelinePointResponse&gt;**](AmICitedIndexBloatTimelinePointResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedIndexBloatTimelineResponse } from 'flowhunt';

const instance: AmICitedIndexBloatTimelineResponse = {
    date_range,
    directory,
    platforms,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
