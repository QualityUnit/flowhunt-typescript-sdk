# AmICitedSiteOperatorTimelineResponse

The daily series, and the bounds a reader needs to trust them.  One polarity at a time: `include` scoped a search to a domain and `exclude` suppressed it, so a series summing the two would plot a number that means nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**polarity** | [**SiteOperatorPolarity**](SiteOperatorPolarity.md) |  | [default to undefined]
**dates** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**series** | [**Array&lt;AmICitedSiteTimelineSeriesResponse&gt;**](AmICitedSiteTimelineSeriesResponse.md) |  | [optional] [default to undefined]
**others** | [**AmICitedSiteTimelineOthersResponse**](AmICitedSiteTimelineOthersResponse.md) |  | [optional] [default to undefined]
**truncated** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedSiteOperatorTimelineResponse } from 'flowhunt';

const instance: AmICitedSiteOperatorTimelineResponse = {
    polarity,
    dates,
    series,
    others,
    truncated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
